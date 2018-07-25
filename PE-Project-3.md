### Requirements
* packet size, header size 이상한 것 확인
* channel 확인
* 2:1에서 sender 너무 빠르게 끝나는 것
  * tx power 세기? RSSI 신호 강도 체크
  * mote 문제? telosb
  * CCA 설정? threshold, 재전송 수, backoff
  * CSMA 구현 문제?
* 그래프 그릴 때, 패킷 수로 나눠서 따라서 다시 그리기
* duty cycle rate에 따른 속도 그래프
* PER이 너무 낮은 것
  * sender 측 send call의 return값을 확인 (1 or 0)
  * sender 측 auto-ACK이 켜져 있는지 확인
  * auto-ACK이 켜져 있다면 ACK 값을 확인 (1 or 0)
  * **send 사이사이에 delay(~5ms) 넣어보기**

## header sizes?
* chameleon: 4 bytes (2: channel#, 2: sender addr(broadcast))
* contikimac-framer: 2 bytes (id, len)
* 802.15.4-framer: 9 bytes
* **total: 15 + 2(checksum) bytes**

## PER이 너무 낮은 것
* sender의 문제
* cc2420: TX_COLLISION (800번의 loop: LOOP_20_SYMBOLS 동안 channel 확인, 실패) --> cca threshold 조절
* csma: neighbor queue full, packet drop --> delay 실험


## 확인할 수 있었던 것들
* 기본 CCA threshold = -90
* 기본 CSMA max backoff = 5, max retries = 7

