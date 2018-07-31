### Requirements
* 일부러 delay를 주는 것 대신 callback을 사용하여 하나의 tx가 완료된 이후 바로 tx

## 구현
* callback: 함수 포인터를 하나 더 넘기면 가능
```C
static void
broadcast_recv(struct broadcast_conn *c, const linkaddr_t *from){
}

static void
broadcast_sent (struct broadcast_conn *ptr, int status, int num_tx){
}

static const struct broadcast_callbacks recv_callbacks = {broadcast_recv, broadcast_sent};
```
* MAC_TX_OK를 받았을 때, 다시 전송 -> 이벤트(sync) 처리방식 사용
* CSMA에서도 사용 가능한 방식
  * 모든 시도가 실패했을 경우 -> 실패
  * 한번이라도 성공한 경우 -> 성공

```C
static void
broadcast_sent (struct broadcast_conn *ptr, int status, int num_tx){

  if (status == MAC_TX_OK)
    tx_count++;
//else
//  printf("broadcast sent: %d\n",status);

  // start next tx
  process_post(&sender_proc, PROCESS_EVENT_CONTINUE, "");
}
```

## 중간에 알게 된 것들
* nullmac 에서 collision을 detect?
  * cca 를 20 symbols 동안 수행
  * cca에 실패할 경우 RADIO_TX_COLLISION 리턴
