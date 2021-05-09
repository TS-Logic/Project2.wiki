```
struct tm {
int tm_sec; /* seconds /
int tm_min; / minutes /
int tm_hour; / hours /
int tm_mday; / day of the month /
int tm_mon; / month /
int tm_year; / year /
int tm_wday; / day of the week /
int tm_yday; / day in the year /
int tm_isdst; / daylight saving time */
};
```
## timecmp 함수의 경우 tm_hour, tm_min값을 이용하여 최근 수정된 시간을 비교