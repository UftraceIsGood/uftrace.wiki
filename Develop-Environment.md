# 개발환경 구축 방법
### Windows, Mac OS
설치가 불가하여 VM 사용

### Linux 환경에서 설치

~$ git clone https://github.com/namhyung/uftrace.gith

~$ cd uftrace

~$ cd uftrace

~/uftrace$ sudo misc/install-deps.sh

~/uftrace$ ./configure

~/uftrace$ make

~/uftrace$ sudo make install

~/uftrace$ uftrace --version        //설치 및 버전 확인



### 개발 환경 구축 Issue 사항

![](https://lh5.googleusercontent.com/8RhScOpUb8J5GBkkcTV_0BuhJFOU2SWN0ItN-bRqZk-FMejnDQLtE4D6yAFn1nkj900RoLmlREVomXE4BqNb4cjg2BJX97PYPsEHLms)

이때 misc/install-deps.sh에서 “not supported distro, so please install packages manually.”라는 에러 메시지를 출력할 수 있다. 이때는 misc/install-deps.sh 파일 내에 환경에 맞는 패키지 관리자 위치에 OS명을 삽입해주면 된다. 본인의 경우 debian계열인 kali를 인식하지 못하여 kali 키워드를 추가해주었다. 자세한 내용은 아래 커밋 참고 https://github.com/namhyung/uftrace/pull/1118/commits/8ee8995030209cda9540d6a0fab51be126408437
