---
title: "환불 요청 하나에 왜 두 번 저장할까? LangGraph 체크포인트와 서비스 DB"
date: 2026-11-28
tags: ["LangGraph", "PostgreSQL", "체크포인트"]
categories: ["AI Engineering"]
---

환불 승인 흐름을 그리다가 ‘저장’이라는 화살표를 두 번 그렸다. 하나는 API 서버에서 서비스 DB로, 다른 하나는 에이전트 서버에서 체크포인트 저장소로 향했다. 둘 다 같은 환불 건인데, 왜 두 번 기록할까? 두 서버가 어느 저장소를 사용하는지는 [전체 시스템 구성도](/post/customer-support-agent-design/)에서 볼 수 있다.

관리자 화면에는 **어떤 환불이 승인 대기 중인지** 보여 줘야 한다. 에이전트는 **승인이 오면 어느 단계에서 일을 이어갈지** 기억해야 한다. 한 사건을 두고 서로 다른 질문에 답하는 기록이다.

## 체크포인트에는 무엇이 남을까

LangGraph에서 노드는 그래프가 수행하는 작업 하나다. 그래프에 체크포인터(checkpointer)를 연결하면, 그래프는 실행 단계(super-step)의 경계마다 상태의 스냅샷을 남긴다. 그 스냅샷이 체크포인트다. 한 단계에서 여러 노드를 병렬로 실행할 수도 있다.

체크포인트는 `thread_id`별로 묶인다. 한 대화에 같은 ID를 쓰면 다음 메시지가 왔을 때 이전 상태를 읽을 수 있고, 실행이 실패하면 저장된 상태에서 남은 작업을 다시 시도할 수 있다. 사람의 승인을 기다리며 멈춘 실행도 같은 원리로 재개한다. 서버가 재시작된 뒤에도 이어가려면 체크포인트가 프로세스 밖에 남아 있어야 한다. 메모리에만 보관했다면 재시작할 때 사라진다. [LangGraph 체크포인터 문서](https://docs.langchain.com/oss/python/langgraph/checkpointers)

설계도에 적은 ‘Checkpoint Store’는 이 체크포인트를 보관하는 곳을 뜻한다. LangGraph 공식 문서에서 `Store`는 여러 스레드에 걸쳐 사용자 선호 같은 데이터를 보관하는 별도 기능의 이름이다. 이 글에서는 혼동을 피하려고 설계도의 구성 요소를 ‘체크포인트 저장소’라고 부른다. [LangGraph의 상태 저장 방식](https://docs.langchain.com/oss/python/langgraph/persistence)

## 같은 환불 요청을 두 곳에서 보면

| | 서비스 DB | 체크포인트 저장소 |
|---|---|---|
| 환불 요청에 남는 기록 | 고객 메시지, 승인 요청, 대기·승인·거절 상태 | 그래프의 상태, 도구 호출 결과, 승인을 기다리며 멈춘 작업 |
| 이 기록으로 하는 일 | 관리자가 대기 목록을 열고 고객이 대화 이력을 조회한다. | 에이전트가 승인 결과를 받아 다음 작업을 진행한다. |
| 이 설계에서 읽고 쓰는 주체 | API 서버 | 에이전트 서버 |

처음에는 에이전트가 이전 대화를 읽을 수만 있으면 된다고 생각했다. 그런데 환불 요청을 처리하다가 어디서 멈췄는지도 에이전트가 남겨야 한다. 그래서 에이전트 서버에는 체크포인트를 **읽고 쓸 권한**을 주고, 고객 메시지나 승인 요청은 API 서버가 기록하도록 나눴다.

## PostgreSQL에는 어떻게 저장할까

이 글에서 살펴본 버전은 `langgraph` 1.2.24, `langgraph-checkpoint` 4.3.2, `langgraph-checkpoint-postgres` 3.2.1이다. PostgreSQL용 체크포인터를 처음 설정할 때 패키지의 마이그레이션이 다음 테이블을 만든다. [3.2.1 버전의 테이블 정의](https://raw.githubusercontent.com/langchain-ai/langgraph/checkpointpostgres%3D%3D3.2.1/libs/checkpoint-postgres/langgraph/checkpoint/postgres/base.py)

| 테이블 | 담는 내용 | 대표 열 |
|---|---|---|
| `checkpoints` | 체크포인트와 메타데이터 | `thread_id`, `checkpoint_id`, `parent_checkpoint_id`, `checkpoint`, `metadata` |
| `checkpoint_blobs` | 별도로 저장하는 채널 값 | `thread_id`, `channel`, `version`, `type`, `blob` |
| `checkpoint_writes` | 개별 작업이 기록한 값 | `thread_id`, `checkpoint_id`, `task_id`, `idx`, `channel` |
| `checkpoint_migrations` | 적용한 마이그레이션 번호 | `v` |

위 세 데이터 테이블의 기본 키는 모두 `thread_id`로 시작한다. 맨 아래 테이블은 패키지의 스키마 버전을 관리하므로 `v`를 기본 키로 쓴다.

## DB 서버까지 나눠야 할까

서비스 테이블과 체크포인트 테이블은 같은 PostgreSQL에 둬도 된다. 다만 테이블 이름만 구분하고 두 서버가 같은 계정을 쓰면, 에이전트 서버에도 그 계정이 가진 서비스 데이터 접근 권한이 생긴다.

같은 DB 안에서도 스키마와 계정을 나누고 필요한 권한만 부여하면 두 기록의 소유권을 구분할 수 있다. 이 경우 저장 공간과 처리 자원은 공유하고, DB 장애의 영향도 함께 받는다. DB 서버까지 나누면 체크포인트 쓰기 부하나 DB 자체의 장애를 격리하기 쉬워지는 만큼 운영할 대상도 늘어난다.

이 설계에서 정한 것은 **누가 어느 기록을 읽고 쓰는지**까지다. 체크포인트가 얼마나 빨리 쌓이는지 측정한 뒤 물리적으로 분리할지를 판단하기로 했다. 여기서 함께 둘지 검토한 대상은 서비스 DB와 체크포인트뿐이다. 환불을 실제로 처리하는 외부 업무 시스템은 자체 DB를 관리한다.
