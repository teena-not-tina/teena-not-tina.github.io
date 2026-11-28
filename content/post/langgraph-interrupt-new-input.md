---
title: "LangGraph interrupt 이후 일반 입력과 Command(resume)의 차이"
date: 2026-11-28
tags: ["LangGraph", "interrupt", "체크포인트"]
categories: ["AI Engineering"]
---

LangGraph에서 같은 `thread_id`를 보냈다고 해서 모든 입력이 멈춘 작업을 이어 주는 것은 아니다. **일반 입력**은 저장된 상태에 새 값을 반영하고 그래프의 시작점에서 실행한다. **`Command(resume=...)`**는 현재 대기 중인 `interrupt()`에 값을 전달한다. 앞선 작업이 사람의 승인을 기다리는 동안 같은 스레드로 새 메시지가 들어오면, 나중에 보낸 승인이 어느 작업에 도착할까?

두 그래프에 같은 순서로 메시지를 넣어 봤다. 하나는 모든 메시지가 승인 노드를 지나고, 다른 하나는 특정 요청만 승인 노드를 지난다. 실험 환경은 LangGraph 1.2.24와 `InMemorySaver`다. 출력에 나오는 두 메시지는 승인 대상인 첫 작업과 그사이에 들어온 별개의 질문을 구분하는 실험 입력이다. [에이전트의 승인 대기 설계](/post/customer-support-agent-design/)

## 새 질문과 승인 응답

두 실험 모두 입력 순서는 같다. 먼저 승인이 필요한 작업을 요청하고, 승인이 오기 전에 새 질문을 보낸 뒤, 마지막에 승인 응답을 넣었다.

```python
cfg = {"configurable": {"thread_id": "t1"}}
app.invoke({"text": "환불 요청"}, cfg)          # 1) 첫 입력
app.invoke({"text": "배송은 언제 와요?"}, cfg)   # 2) 일반 입력
app.invoke(Command(resume=True), cfg)           # 3) resume
```

승인 노드가 `interrupt()`를 호출하면 그래프는 외부 입력을 기다린다. 이때 일반 입력을 보내면 저장된 상태에 새 입력을 반영하고 그래프의 시작점에서 실행한다. 반면 `Command(resume=True)`를 보내면 대기 중인 노드를 처음부터 다시 실행하고, 해당 `interrupt()` 호출이 `True`를 반환한다. [LangGraph의 입력과 재개 방식](https://docs.langchain.com/oss/python/langgraph/checkpointers) · [interrupt 재개 설명](https://docs.langchain.com/oss/python/langgraph/interrupts)

```mermaid
flowchart TB
    W["승인을 기다리는 스레드"] -->|"일반 입력"| N["시작점에서 새 실행"]
    W -->|"Command로 재개"| R["대기 중인 노드를 다시 실행"]
    R --> V["interrupt 호출이 재개 값을 반환"]
```

## 실험 1. 모든 메시지가 승인 노드를 지날 때

첫 그래프는 준비(`prepare`), 승인(`approve`), 마무리(`finish`) 순서로 진행한다. 첫 작업이든 새 질문이든 승인 단계에서 같은 문구를 보여 준다.

```text
1) 첫 입력
  [run] prepare, text = 환불 요청
  [run] approve: before interrupt
  result: {'text': '환불 요청', '__interrupt__': [Interrupt(value='승인하시겠습니까?', id='c1fd02a0997ad4a26a92d23922f73633', response_schema=None)]}
[1 직후] next=('approve',) interrupts=['승인하시겠습니까?'] values={'text': '환불 요청'}
2) 일반 입력
  [run] prepare, text = 배송은 언제 와요?
  [run] approve: before interrupt
  result: {'text': '배송은 언제 와요?', '__interrupt__': [Interrupt(value='승인하시겠습니까?', id='06ce1506c17eeb931f36cbedf232d06b', response_schema=None)]}
[2 직후] next=('approve',) interrupts=['승인하시겠습니까?'] values={'text': '배송은 언제 와요?'}
3) Command(resume=True)
  [run] approve: before interrupt
  [run] approve: resumed with True
  [run] finish, text = 배송은 언제 와요? / approved=True
  result: {'text': '배송은 언제 와요? / approved=True'}
[3 직후] next=() interrupts=[] values={'text': '배송은 언제 와요? / approved=True'}
```

첫 번째와 두 번째 입력 직후의 `next`가 모두 `('approve',)`다. 여기까지만 보면 처음 요청이 그대로 승인을 기다리는 듯하다. 그런데 두 번째 입력에서도 `prepare`가 실행됐고, 승인 대기를 식별하는 ID는 `c1fd…`에서 `06ce…`로 바뀌었다.

마지막 줄을 보면 차이가 분명하다. 승인 표시가 붙은 텍스트는 **‘배송은 언제 와요?’**다. 새 실행이 같은 승인 노드에 도착해 새로 대기했고, 마지막에 보낸 승인은 그 대기에 적용됐다.

## 실험 2. 승인 대상만 승인 노드를 지날 때

두 번째 그래프는 메시지에 특정 키워드가 있을 때만 승인 단계로 간다. 두 번째 질문은 `chat`에서 끝난다.

```python
g.add_conditional_edges("chat", lambda s: "approve" if "환불" in s["text"] else END, ["approve", END])
```

```text
1) 첫 입력(환불)
  [run] chat, text = 환불 요청
  [run] approve: before interrupt
[1 직후] next=('approve',) interrupts=['승인하시겠습니까?'] values={'text': '환불 요청'}
2) 일반 입력(환불 아님)
  [run] chat, text = 배송은 언제 와요?
  result: {'text': '배송은 언제 와요?'}
[2 직후] next=() interrupts=[] values={'text': '배송은 언제 와요?'}
3) Command(resume=True)
  result: {'text': '배송은 언제 와요?'}
[3 직후] next=() interrupts=[] values={'text': '배송은 언제 와요?'}
```

이번에는 배송 질문을 받은 직후 `next=()`, `interrupts=[]`가 된다. 그 뒤 `Command(resume=True)`를 보내도 노드가 하나도 실행되지 않고 배송 질문만 그대로 돌아왔다. 이 시점에 확인한 것은 스레드의 최신 상태다. **그 상태에서 재개할 승인 작업은 없었다.**

## 대기 중에 새 입력을 허용하는 세 가지 설계

화면에 대화가 하나여도 그 안에는 독립적으로 끝나는 작업이 여럿 있을 수 있다. 두 실험 모두 사용자는 두 번째 메시지를 보낼 수 있었지만, 그 뒤에 같은 스레드로 보낸 승인으로는 첫 작업을 재개할 수 없었다. 이 조건에서 비교한 선택지는 다음과 같다.

| 설계 | 사용자와 승인 흐름에 생기는 일 |
|---|---|
| 승인 대기 중에는 새 메시지를 받지 않는다. | 한 스레드를 순서대로 처리하기 쉽지만, 사용자도 승인이 끝날 때까지 기다려야 한다. |
| 승인 대기 흐름에 별도 스레드를 둔다. | 사용자는 대화를 계속할 수 있다. 승인 요청과 재개할 스레드를 연결해 관리해야 한다. |
| 승인 요청을 서비스 DB에 남기고 현재 턴을 끝낸다. | 관리자가 승인하면 API 서버가 외부 작업을 실행하고 결과를 알린다. 그래프를 멈춰 둘 필요가 없다. |

이 설계에서는 두 번째 방식인 별도 스레드를 잠정안으로 두었다. 사용자는 같은 대화에서 새 질문을 할 수 있고, 승인 응답은 해당 요청을 기다리는 실행에 전달할 수 있기 때문이다. 관찰 범위는 위 두 그래프와 메모리 체크포인터까지다. PostgreSQL 체크포인터나 다른 버전에서 같은 실험을 하지는 않았다.
