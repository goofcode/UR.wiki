### Prerequisite
 - 실제 실험과 simulation 모두 진행
 - stack을 최대한 간단하게 만들어 실험할 것
 - Null MAC과 CSMA 두 방식에 대해 모두 실험할 것
 - 각각의 실험에서 [패킷 크기에 따른 초당 Tx, Rx 패킷 수] 그래프와 이로부터 [패킷 크기에 따른 Tx, Rx bps] 그래프를 그릴 것
 
 > contiki-ng에서는 가장 간단한 형태의 network stack인 null net을 지원하지만, contiki-ng에서의 null MAC은 tx, rx 자체를 하지 않음. 

 > 따라서 패킷을 실제로 보내는 것이 불가능하고, CSMA와의 비교도 불가능하다고 판단되어, contiki-os에서 rime broadcast + nullmac + nullrdc + framer_nullmac 세팅으로 실험을 진행하는 것으로 결정함.
  
---
## Makefile
```make
all: sender receiver

CONTIKI = ../..

CFLAGS += -DPROJECT_CONF_H=\"project-conf.h\"
CONTIKI_WITH_RIME = 1

include $(CONTIKI)/Makefile.include
```

## project-conf.h
```C
#define NETSTACK_CONF_RDC nullrdc_driver
#define NETSTACK_CONF_MAC nullmac_driver
#define NETSTACK_CONF_FRAMER framer_nullmac
```

## sender.c
  - 원활한 실험을 위해 sender는 5초의 delay 후에 패킷을 보내기 시작.
  - while loop을 쉬지 않고 수행할 경우, 프로세스가 재시작되는 문제가 있음. while loop 내에 PROCESS_PAUSE() 추가.
  - floating point 미지원으로 초당 패킷 수를 내부적으로 계산 불가. 시작, 끝 clock과 CLOCK_SECOND를 마지막에 출력.

```C
#include "contiki.h"
#include "net/rime/rime.h"
#include "project1.h"

#include <stdio.h> /* For printf() */

/*---------------------------------------------------------------------------*/
PROCESS(project_1_sender, "sender process");
AUTOSTART_PROCESSES(&project_1_sender);
/*---------------------------------------------------------------------------*/

static void
broadcast_recv(struct broadcast_conn *c, const linkaddr_t *from)
{
  /* do nothing */
}
static const struct broadcast_callbacks broadcast_call = {broadcast_recv};
static struct broadcast_conn broadcast;

PROCESS_THREAD(project_1_sender, ev, data)
{
  static uint8_t payload[PKT_SIZE] = {0,};
  static int count = 0;
  static struct etimer et;
  static clock_time_t start, end;

  PROCESS_EXITHANDLER(broadcast_close(&broadcast));
  PROCESS_BEGIN();

  printf("Wait for receiver\n");
  etimer_set(&et, 5 * CLOCK_SECOND);
  PROCESS_WAIT_EVENT_UNTIL(etimer_expired(&et));

  broadcast_open(&broadcast, 129, &broadcast_call);

  start = clock_time();

  while (count < MAX_PKT_NUM){

    packetbuf_copyfrom(payload, PKT_SIZE);
    broadcast_send(&broadcast);

    count++;

    PROCESS_PAUSE();

#if TX_DELAY_SEC != 0
    etimer_set(&et, TX_DELAY_SEC * CLOCK_SECOND);
    PROCESS_WAIT_EVENT_UNTIL(etimer_expired(&et));
#endif
  }

  end = clock_time();

  printf("%d packets (length: %u) sent in %u clock (CLOCK_SECOND: %lu)\n", count, PKT_SIZE, end-start, CLOCK_SECOND);

  PROCESS_END();
}
```

## receiver

## 1. one-to-one without tx delay

