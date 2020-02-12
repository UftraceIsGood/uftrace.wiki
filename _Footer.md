## 이정원

1. commit 링크:
https://github.com/namhyung/uftrace/commit/eed33516063b5bbdd1aa5e57d3f3d7a4477430af
2. commit 메시지 해석:
### filter: Fix address size for 64 bit
Honggyu reported that 32-bit systems see an error when replaying.  It
was because filters have 'unsigned long' type for addresses.  As they
are used for replay as well, we should use same size (64-bit) in any
case.

Fixed: #786
Fixed: #1045

Signed-off-by: Namhyung Kim <namhyung@gmail.com>

### filter : 주소 사이즈를 64bit로 수정
Honggyu씨가 replaying할 때 32bit 시스템에서 에러가 보인다고 했습니다. filter들이 주소로 ‘unsigned long’ 타입을 사용하기 때문입니다. 그것들은 replay에서 자주 쓰이기 때문에, 어느 상황에서는 같은 사이즈(64bit)를 사용해야합니다.

Issue #786
https://github.com/namhyung/uftrace/issues/786
x86_64에서 $ ufrace replay 실행        
    realloc is 8.

같은 데이터를 ARM 32-bit board 으로 전송해 $ uftrace replay 실행
    realloc is 4.

3. commit 코드 (주요)수정분 캡쳐:






4. commit 코드 수정내용 간략해석(이해가 가능한지점까지):
[utils/auto-args.c] 포인터의 주소를 uintptr_t 타입으로 저장하도록 수정
[utils/filter.c] unsigned long(32 bit)으로 정의된 변수를 uint64_t(64 bit) 정의로 수정하고 관련 변수명도 수정
[utils/filter.h] 구조체 안에 unsigned long(32 bit)으로 정의된 주소 관련 변수 start 와 end 변수를 uint64_t(64 bit)로 수정