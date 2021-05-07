- stat(): 파일의 정보를 받아오는 함수

```c++
#include <sys/types.h>
#include <sys.stat.h>
#include <unistd.h>

int stat(const char* path, struct stat* buf);
```

- const char* path: 파일의 경로
- struct stat* buf: 파일의 정보가 들어가는 구조체 포인터