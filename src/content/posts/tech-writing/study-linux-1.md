---
title: "리눅스 중앙 서버 - 클라이언트 구축 및 연동"
slug: "study-linux-1"
category: "tech-writing"
date: "2026-12-30"
---


# 네트워크와 컨테이너 생성
## 네트워크 생성
두 개의 컨테이너를 만들고, 두 컨테이너가 서로 통신할 수 있도록 네트워크를 만든다.
명령어

```
docker network create --subnet=10.77.0.0/24 net
```
docker network create: 새로운 Docker 네트워크 생성
--subnet=10.77.0.0/24 : 사용할 IP주소 대역 지정
net: 네트워크 이름(지은 것)

## 컨테이너 생성
중앙 서버와 클라이언트 역할을 할 컨테이너를 각각 두 개 생성한다.
명령어

```
docker run -it --name central --network net --ip 10.77.0.10 ubuntu:24.04 /bin/bash
```
-it: 표준 입력을 활성화 하는 옵션&터미널과 비슷한 환경을 만드는 옵션
--name central: 컨테이너 이름 지정
--network net: 연결할 네트워크
--ip 10.77.0.10 컨테이너의 IP 주소
ubuntu:24.04 : 사용할 이미지
/bin/bash: 실행할 셸
![dockerps.png](/images/dockerps.png)
두 컨테이너가 실행되고 있는 화면

# 마운트와 백업
(여기부터는 예시 코드를 참고했습니다.)
```
sudo docker exec -it central bash
```
sudo: 현재 사용자에게 실행 권한이 없어서 관리자 권한으로 실행함
docker exec: 뒤에 지정되는 컨테이너에서 새로운 명령어 실행 
-i: 표준 입력을 열어 두어서 사용자 입력을 받을 수 있게 함
-t: 가상 터미널을 할당
central bash: 컨테이너 내부에서 Bash 셸 실행
=> 실행 중인 container central에서 bash 셸을 실행하고 -it 옵션을 통해 사용자가 직접 셸을 조작할 수 있게 하는 명령어

![touchfile.png](/images/touchfile.png)
central 에서 만든 파일이 client에서 확인했을 때 보임

![touchfile2.png](/images/touchfile2.png)
반대로 client에서 만든 파일이 central에서 확인하면 보임

![backup.png](/images/backup.png)
client에서 만든 압축 파일이 central에 저장됨

![backupscript.png](/images/backupscript.png)
backup.sh를 실행했을 경우, client에 있는 /srv/project/releases/v2 폴더가 백업되어 mount 되는 스크립트
## 스크립트 설명
1. 백업 대상
```
SRC="/srv/project/current"
```
이 부분을 통해 어떤 폴더를 백업하는 것인지 알 수 있다.(current라는 이름의 폴더는 만든 적이 없다. current는 만들었던 폴더 중, /srv/project/releases/v2를 가리키는 심볼릭 링크이다.)

2. 각 스크립트의 주요 기능
readlink: 실제 백업 대상의 경로 확인
date: 날짜와 시간으로 파일명 생성
tar: 폴더 압축
chown, chmod: 파일 소유자 및 권한 설정
rm: 백업파일 중 최근 5개만 유지하도록 나머지를 삭제
findmnt: 마운트 여부 확인
cp: central에 백업 파일 복사
cmp: 원본과 복사본 내용 일치 여부 확인
log(): 작업 기록 저장

# 1:1 채팅
c로 작성된 client와 central이 채팅을 주고받는 프로그램

![chat.png](/images/chat.png)
central에서 ./talk 파일을 실행하고 client에서 접속하면 양측 간의 채팅이 시작됨

![pidppid.png](/images/pidppid.png)
fork()로 만들어졌기 때문에 central과 client의 pid와 ppid가 동일한 것을 알 수 있음

## talk.c 설명
##### 기능
fork를 이용하여 두 서버 간의 실시간 양방향 채팅을 하게 해 주는 c 코드
##### 구조
central과 client모두 fork()를 실행하여 부모와 자식 프로세스를 생성
- 부모 프로세스: 키보드 입력을 상대에게 전송
- 자식 프로세스: 상대방의 메시지를 화면에 출력
=> 서로 입력을 기다리지 않고 메시지 송수신 사능
##### 코드 주요 파트 설명
```
static void die(const char *msg) {
    perror(msg);
    exit(1);
}
```
오류 발생 시 오류 메시지를 출력하고 exit()을 이용하여 종료시키는 함수
```
static void on_child_exit(int sig) {
    (void)sig;
    _exit(0);
}
```
자식 프로세스가 종료될 경우 부모 프로세스가 종료되게 하는 함수
```
static int open_socket(const char *host)
```
서버와 클라이언트의 네트워크 연결을 담당
host가 NULL일 경우 서버/"central" 같은 값일 경우 클라이언트로 결정됨
```
static void copy(int from, int to,
                 const char *label)
{
    char buf[1024];
    ssize_t n;

    while ((n = read(from, buf, sizeof buf)) > 0) {
        if (label) {
            printf("%s", label);
            fflush(stdout);
        }

        for (ssize_t sent = 0; sent < n; ) {
            ssize_t w = write(to, buf + sent,
                               (size_t)(n - sent));
            if (w <= 0) return;
            sent += w;
        }
    }
}
```
최대 1024byte의 데이터를 읽고 읽은 데이터를 write()로 전송하되 모든 데이터가 전송되도록 반복문을 사용하여 데이터를 읽고 전송하는 코드
```
signal(SIGCHLD, on_child_exit);

pid_t pid = fork();

if (pid < 0) die("fork");
```
fork를 이용하여 부모와 자식 프로세스를 생성. fork()는 현재 프로세스를 복제하여 새로운 자식 프로세스를 생성하는 시스템 호출으로, 부모와 자식은 같은 TCP 연결을 참조하는 소켓 파일 디스크립터를 상속받아 사용함. 그래서 위와 같이 pid, ppid가 같게 되는 것임.

# 헬스체크
client의 상태를 점검하는 스크립트

![healthcheck.png](/images/healthcheck.png)
디스크, 메모리, 마운트 상태 점검

![auto.png](/images/auto.png)
5초마다 서버의 상태를 자동 점검해 central로 보내고, 중간에 일부러 끊어 WARN으로 상태가 바뀌었다가 다시 연결해 OK로 바뀜
## 스크립트 및 코드 설명
### health.sh
서버의 상태를 주기적으로 검사하고, 문제가 발견되면 경고를 출력하는 스크립트
```
DISK_LIMIT="${DISK_LIMIT:-80}"
MEM_LIMIT="${MEM_LIMIT:-90}"
BACKUP_HOURS="${BACKUP_HOURS:-26}"
BACKUP_DIR="/srv/backup"
MNT="/mnt/hub"
```
검사에는 기준이 필요하므로, 어떤 기준에 따라 경고와 허용 등을 판단할 것인지 결정한 스크립트
```
run_checks() {
    warnings=()
    lines=()

    check_disk
    check_memory
    check_mount
    check_backup
}
```
디스크 사용량, 메모리 사용량, 마운트 상태, 백업 상태를 검사하는 함수를 실행하는 부분
### server.c
TCP Echo Server를 구현한 c 프로그램으로 client가 보낸 데이터를 central에서 화면에 출력하고, 받은 데이터를 client에게 돌려보내는 역할
```
char buf[1024];
ssize_t n;

while ((n = read(fd, buf, sizeof buf)) > 0) {
    printf("[recv] %.*s", (int)n, buf);
    fflush(stdout);
```
```
ssize_t sent = 0;

while (sent < n) {
    ssize_t w = write(fd, buf + sent,
                      (size_t)(n - sent));

    if (w <= 0) break;
    sent += w;
}

if (sent < n) break;
```
이 두 코드 부분이 데이터를 수신하고, 받은 데이터를 돌려보내느 부분이다.
이 서버를 이용해 client의 상태 검사 결과를 central에서 확인 가능함.

# 사용 코드
example 파일의 코드를 사용함.