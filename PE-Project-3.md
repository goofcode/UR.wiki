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
