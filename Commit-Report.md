# Commit 분석 보고서
### 윤대헌
1. commit 링크: https://github.com/namhyung/uftrace/commit/adaf81bbca221c3cd620fa0be3e05ec3f05f01ed#diff-55d9951cf014e98a105110179653f9df
2. commit 메시지 해석:
test: Update basic abc testcase (abc 파일 테스트 테이스를 업데이트했습니다.)
The abc test is to check basic functionality of the ftrace.  Rename it and update the testcode to exit with 0 normally. (abc파일은 (u)ftrace의 기본적인 기능을 확인할 수 있습니다. 정상적으로 탈출하기 위해(0 반환) 테스트코드를 업데이트 하고 이름을 바꾸었습니다.)

3. commit 코드 (주요)수정분 캡쳐:

![](https://lh4.googleusercontent.com/FMzq9Nu6Tb2JDLbIiO8lK6cMg8jTNy2UgkXvx-1HPuPHd7qMQ1SjtxaJoAPzWdN1IWvtmj09HOnNUY2rtl3m9Gp9rYMNE5u2WfKcH1dLPKKcHzYvNuj4lppScBIbL7iYXYw4pqD6)

4. commit 코드 수정내용 간략해석(이해가 가능한지점까지)
 test를 실행할수 있는 파이썬 파일이 생김과 동시에, s-abc.c에서 입력 인수를 받는 부분이 생긴 것을 확인할 수 있었다.
 t001_basic.py는 s-abc.c을 uftrace로 실행했을 때의 정답을 적어놓은 곳이다.
s-abc.c의 첫 파일 생성일이 6년 전이고, t001_basic.py의 첫 파일 생성일이 5년 전이니 테스트 케이스 추가는 나중에 했음을 확인했다.

### 김예린
1. commit 링크: https://github.com/namhyung/uftrace/commit/44e72f60da9de3e14b1d69d1550735aacd0d6d51#diff-9a09b4dfda82e3e665e31092d1c3ec8d

2. tui: support a way to change sort key in TUI report mode
Added function to sort by key when pressing 's' key in TUI report mode.
The 's' key changes to sort order when the current window is in report mode, then set the cursor to the top.

3. commit 코드 (주요)수정분 캡쳐:

![](https://lh3.googleusercontent.com/VRH_rh3TTGmDFH7A0DTU72Yl7QTnHYv8RjFRZSFoKSdZnIjw7MZPJrGd3yGMcDYhmH4uwIk6ljTFEa735OH73LuTgJuowgjoxIWGINAS)
![](https://lh3.googleusercontent.com/F8qJJtUozwRrkLULeEE4MQnUE9jl1LPR_WPbUbbNF-QhtPT1CsmejT_PXU7L38avae-G5ayuRQaCZ7HVKPfCob9KGsuXXJPauGsPRZbS5-a5LGjNEXV-pQ8hBcN6sKJYw7gO-T-8)

4. commit 코드 수정내용 간략해석(이해가 가능한지점까지):
이번 커밋에 추가된 기능은 TUI report 모드에서 정렬 키를 변경하는 방법입니다.
TUI는 사용자가 키와 같은 UI를 이용하여 터미널 창에서 graph, report 등의 다른 명령어의 실행결과 쉽게 탐색 가능하게 해주는 기능인데, TUI의 report 모드에서  's'키를 누르면 현재 창이 report 모드에 있을 때 다음 열의 항목으로 정렬 순서를 변경한 다음 커서를 맨 위로 설정합니다.
> uftrace-report - 기록된 데이터의 통계와 요약 정보를 출력한다.

### 김도현
1. commit 링크: https://github.com/namhyung/uftrace/commit/f0418cecad811883d9dd299aa9309f5ca2ec5dcd

2. commit 메시지 해석:
깊게 중첩된 재귀문이 있는 경우, 기존에는 호출이 있을 때마다 호출을 시도하여, 작은 깊이에도 최대 호출(1024)을 초과한다고 Segmentation fault를 제출했습니다. 해당 커밋을 통해 호출이 깊게 중첩되었을 경우에는 기록된 데이터를 flush하여 모든 호출이 정상 실행되도록 합니다.

3. commit 코드 (주요)수정분 캡쳐:

![](https://lh3.googleusercontent.com/GRLneNs8HgWG99pMB7LSg8At7qjgQ3oTQrmUif6d7_tlIusUArq62OdYieCr4_FCo5qQ-5rF1YfzM9l6uhK2qyXZ5tBlbZTbrAR-cgKqxmBpHX9BEqETsuCwowPKuz-V1c9zRu4e)
![](https://lh6.googleusercontent.com/MkhN6fLPy1RYL3axbZ3anV3eQujihgf2iBuzHHJbNMRrJx5_NqIVFQCO7evNPypLEjGbMxeLSv5MqnCgI4nLFu6LqVYsr1chnXV4Wb6ZoUHOx7CfU9-6ivgi2rnUlF2kDmlAMKhW)

4. commit 코드 수정내용 간략해석(이해가 가능한지점까지):
warned 변수를 mcount_thread_data 구조체 내에 내장시킴
warned가 true인 경우, 단순히 segment fault를 도출시키는 것이 아니라 rstack을 flush시켜준다. (record_trace_data() 함수 이용)

### 임석렬
1. commit 링크 : https://github.com/namhyung/uftrace/commit/8f48521400ee90bd361ca4f03375d133fb92d9ba

2. commit 메시지 해석: 
    Fix memory leak when parsing argspec
    
    This bug was found by Coverity Scan.
    
    Coverity로 찾은 버그 (issue #920 : argument parsing시 Memory leak현상 발생)를 수정함
    
    *Coverity : Synopsys에서 제공하는 애플리케이션 보안 테스팅 솔루션으로 정정 분석 도구이다.  
    *Memory leak : 특정 메모리 공간이 사용되지 않음에도 불구하고 계속 점유되는 현상

3. commit 코드 (주요)수정분 캡쳐:

4. commit 코드 수정내용 간략해석(이해가 가능한지점까지):
입력받은 argument를 파싱하는 함수를 사용할 때, 파싱이 불가한 경우 -1을 return하게 된다. 이때 argument를 받기 위해 할당받은 메모리는 해제 되지 않아서 memory leak현상이 감지되었고, 이를 위해 -1이 return 될 경우 메모리 할당을 해제하는 코드를 추가하였다.
