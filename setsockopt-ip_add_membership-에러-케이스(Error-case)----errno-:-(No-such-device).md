setsockopt 함수로 멀티캐스트를 등록할때 Error가 발생한다면 아래 세 가지 케이스를 확인해야 한다.

1. 멀티 캐스트 주소가 유효한지?
https://stackoverflow.com/questions/34867425/setsockopt-fails-and-returns-1

2. 커널에 multicast가 enable 되어 있는지?
https://tldp.org/HOWTO/Multicast-HOWTO-3.html

3. routing table 설정이 되어 있는가?
https://stackoverflow.com/questions/3187919/error-no-such-device-in-call-setsockopt-when-joining-multicast-group