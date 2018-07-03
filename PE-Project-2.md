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

* node id를 사용해서 unicast?

## project-conf.h
* 설정(project-conf.h)만 변경하여 project 1 과 동일한 코드 사용

```C

#define TEST_CSMA
// #define TEST_DUTY_CYCLE
// #define TEST_DC_CHECK_RATE
// #define TEST_NO_AUTO_ACK

// mac protocol
#undef NETSTACK_CONF_MAC
#ifdef TEST_CSMA
#define NETSTACK_CONF_MAC       csma_driver
#else
#define NETSTACK_CONF_MAC       nullmac_driver
#endif

// duty cycling
#undef NETSTACK_CONF_RDC
#ifdef TEST_DUTY_CYCLE
#undef NETSTACK_CONF_RDC_CHANNEL_CHECK_RATE
#define NETSTACK_CONF_RDC_CHANNEL_CHECK_RATE TEST_DC_CHECK_RATE
#else
#define NETSTACK_CONF_RDC       nullrdc_driver
#endif

// auto ACK
#ifdef TEST_NO_AUTO_ACK
#undef CC2420_CONF_AUTOACK
#define CC2420_CONF_AUTOACK 0
#endif
```

## Results