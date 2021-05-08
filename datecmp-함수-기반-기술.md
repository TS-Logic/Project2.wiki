### datecmp(): 두 파일의 수정 날짜(월, 일)을 비교하는 함수
****
```c++
#include <time.h>

struct tm *localtime(const time_t* timep);
```
- localtime(): time_t값을 활용할 수 있게 가공시켜주는 함수
- const time_t* timep : time_t형 변수를 가리키는 포인터
- struct tm* localtime : 시간 정보가 들어가는 구조체 포인터

```c++
struct tm { 
int tm_sec; /* seconds */ 
int tm_min; /* minutes */ 
int tm_hour; /* hours */ 
int tm_mday; /* day of the month */ 
int tm_mon; /* month */ 
int tm_year; /* year */
int tm_wday; /* day of the week */ 
int tm_yday; /* day in the year */ 
int tm_isdst; /* daylight saving time */ 
};
```