### Requirements
* duty cycling 유무에 따른 속도 측정
  * 있다면 주기에 따른 속도

* auto ACK (h/w ACK) 유무에 따른 속도 측정

* node id 와 unicast

## Experiment
* duty cycle이 없는 상태
  * packet size 별로 auto ACK 유무에 따라 속도 측정

* duty cycle이 있는 상태
  * duty cycling rate 별, packet size 별로 속도 측정

* 

## project-conf.h
* 설정(project-conf.h)만 변경하여 project 1 과 동일한 코드 사용

```C
#define __CSMA__
#define __DUTY_CYCLE__
#define __DC_CHECK_RATE__
#define __AUTO_ACK__

// mac protocol
#undef NETSTACK_CONF_MAC
#ifdef __CSMA_TEST__
#define NETSTACK_CONF_MAC       csma_driver
#else
#define NETSTACK_CONF_MAC       nullmac_driver
#endif

// duty cycling
#undef NETSTACK_CONF_RDC
#ifdef __DUTY_CYCLE__
#define NETSTACK_CONF_RDC_CHANNEL_CHECK_RATE __DC_CHECK_RATE__
#else
#define NETSTACK_CONF_RDC       nullrdc_driver
#endif

// auto ACK
#undef CC2420_CONF_AUTOACK
#ifdef __AUTO_ACK__
#define CC2420_CONF_AUTOACK 1
#else
#define CC2420_CONF_AUTOACK 0
#endif
```

## Results