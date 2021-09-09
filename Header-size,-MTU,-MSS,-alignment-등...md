- 각종 Header size
Ethernet Header : 14 bytes
IP Header       : 20 bytes
TCP Header      : 20 bytes
UDP Header      : 8  bytes
SOME/IP Header  : 16 bytes
SOME/IP + E2E   : 16 bytes + 2~20 bytes
SOME/IP + TP    : 16 bytes + 4 bytes

- MTU (Maximum Transmission Unit) : fragmentation 되지 않은 pactet size. Ethernet network에선 1500 bytes.

- MSS (Maximum Segment Size) : Maximum TCP datagram size로 1460 bytes (MTU(1500 bytes) - IP header(20 bytes) - TCP header(20 bytes)).

- TCP Send buffer

TCP에서 메시지를 write하면 소켓 버퍼(Send socket buffer)에 쌓인후 적절한 시기에 상대방에서 전송되고 버퍼가 지워진다.
버퍼가 가득 찬 상태라면? Blocking 모드에선 Send Socket buffer가 비워질 때까지 Block되고, NonBlocking 모드에선 EAGAIN 혹은 EWOULDBLOCK이라는 에러 리턴함.

- /proc/sys/net/core/wmem_max (send buffer) 로 buffer size 변경 가능

- /proc/sys/net/ipv4/tcp_rmem(tcp_wmem)) 도 있다.
  들어가 보면 숫자 3개가 있다 (min  default  max). default는 16kB이고 이 값으로 초기 default size가 global하게 결정됨.
(https://man7.org/linux/man-pages/man7/tcp.7.html)
(http://likeplex.com/Blog/Archive/27)


- setsockopt()함수로 소켓마다 buffer size 변경 가능 
(https://cjwoov.tistory.com/30)

#include    <sys/socket.h>
int         send(int s,
                 char *msg,
                 int len
                 int flags);

> TCP : 1GB
> UDP : 64kB
> Raw : 32kB

(https://www.ibm.com/docs/en/ztpf/2020?topic=apis-send-send-data-connected-socket)


https://man7.org/linux/man-pages/man7/tcp.7.html
https://cjwoov.tistory.com/30
http://likeplex.com/Blog/Archive/27
https://www.ibm.com/docs/en/ztpf/2020?topic=apis-send-send-data-connected-socket