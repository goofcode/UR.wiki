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
```C
static void
broadcast_sent (struct broadcast_conn *ptr, int status, int num_tx){

  static char msg[] = "";

  if(status == MAC_TX_OK){
    tx_count++;
    process_post_synch(&sender_proc, PROCESS_EVENT_CONTINUE, msg);
  }
}
```

