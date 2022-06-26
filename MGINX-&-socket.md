# MGINX
* 글의 목적: MGIX 웹 서버 구현 사용한 소켓 인터페이스에 대한 정리

## MGINX 구현 목적
* local에서 동작하는 어플리케이션 계층의 통신을 구현한다.
* 여기서 통신은 client, server간의 양방향 통신을 의미한다.

## What is socket?
* 네트워크 통신 구현에 사용되는 **socket 인터페이스**는 아래와 같은 특징을 가지고 있다.
   * 전송 계층에서 stream 형식, datagram 형식을 사용할 수 있다.
   * 인터넷 계층에서는 internet domain으로 바인드할 수 있고, unix domain으로도 가능하다.
   * 경우에 따라서는 외부 프로세스와도 통신을 하면서 내부 프로세스와도 통신을 할 수 있다.
   * 소켓이 네트워크 기능을 담고 있다보니 네트워크 기능을 이용해 IPC로도 사용할 수 있다.

## Why UNIX socket?
* UNIX socket과 일반 network socket은 API를 공유한다.(network socket을 IPC로 사용하는 것도 가능)
* 하지만 내부적인 동작은 다르게 이뤄진다.

### UNIX socket
* 소켓 인터페이스는 함수들의 집합(socket family)이다.
* 양방향 데이터 교환을 허용한다.
* local machine안에서 사용되는 IPC 기법의 한 종류이다.

### TCP/IP socket(network socket)
* socket 프로그래밍은 **네트워크를 통한 프로세스 간 통신**을 허용하는 매커니즘이다.
* 동일한 컴퓨터에서 실행중인 프로세스와 통신할 수 있으나 UNIX 소켓에 비해서 추가작업이 필요하다.
   - 동일 컴퓨터에서 실행하려면 루프백 인터페이스를 활용해야한다.
   - 루프백 주소(127.0.0.1)라고 해도 각각의 계층에서 패킷 헤더를 생성하는 등 overhead가 발생합니다.

### local machine에서 작동하는 웹 서버의 구현
* 따라서 단일머신에서 작동하는 웹 서버의 구현에는 UNIX socket이 적합하다.

---
참고

### what is IPC?
* Inter Process Communication

|구분|해당하는 IPC|비고|
|---|---|---|
|데이터의 흐름|PIPE, Named PIPE|데이터의 흐름이 한쪽으로 흐름(통신을 위해서는 두개가 필요함)|
|메모리 공간|Message Queue||
|메모리 공간 자체를 공유|Shared Memory|양방향|
|메모리 공유에 파일을 이용|Memory Map|양방향|
|메세지 전송|Socket|양방향, Client & Server 구조로 데이터 통신에 적합|

* 네트워크 기능을 IPC로 이용하는 것이 가능하다.
