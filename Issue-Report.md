# Issue Report

## Issue #645
1. Issue 링크: https://github.com/namhyung/uftrace/issues/645
2. Issue 타입(예시: 질문, 버그리포팅, 기능제안 등):  디스플레이 개선 및 기능 제안 검토 
3. Issue 내용 캡쳐:
* 문제 제시 화면
![](https://lh6.googleusercontent.com/LiAnTudsIObCkKQJd7jjESPYggtaURImI12O4WRtIoXXqyavD-JpnYnKkH65jqHLdigZGgtTzcUFHXN0Am1TFmOPRXnQceOblfXlAkSowHV1RKmHEQ3SLupU430HO22qwnsdZOM3)
* 1차 개선 토의
![](https://lh4.googleusercontent.com/FD5MBysEMuy0F-iW8pycrtscOntbMZvsTNle0SZGFpfa1KUiTVEp_NUHh_8OgGAMwvdTh2lAY3PNiNZCEyp-tNBsi-TBbb62Qq9owZSV2-tNUNc8hNSAkw5klA0RHolaiC6Wrbus)
* 2차 개선 결과
![](https://lh4.googleusercontent.com/AMZyCSCauA2doy-QKd3UWC7S391rt2Dr01tK8StTkiTcn9pYTToaTUjbSkr_NuUKe5847D7CeMNSOQ0v41pPcD6ySWiaD0k6U3cLWJsZxL7du0lA9O2IUPCjt0nrExF2jKIYsY-B)
4. Issue 내용 해석: 복잡한 프로세스 및 스레드 실행 시 보다 효과적으로 작업 정보를 표시(graph를 트리형식으로 나타내는 등)하여 사용자가 더 쉽게 이해할 수 있도록 하는 방법을 제시하였습니다.
기존의 방식은 단순히 나열한 방식으로 출력하고 있어서 복잡한 프로세스의 진행 방식을 한눈에 파악하기 어렵다고 제시하고 있습니다. 이에 1차적으로 --threads 옵션 기능을 그대로 살려서 개선한 결과를 보이고 있습니다. 함수/ 프로세스간의 인과관계를 한눈에 확인할 수 있어서 프로세스의 흐름을 파악하는데 좀 더 용이합니다. 2차적으로는 각 프로세스의 runtime을 계산하여 같이 표기하고, c언어 형식으로 사용자가 보기에 좀 더 용이하게 view를 수정하였습니다. threads 실행시 각 작업/기능 수준에서의 분석에 대한 출력을 하나씩 별도로 표시하도록 하였습니다.
