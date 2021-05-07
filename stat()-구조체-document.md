## stat(): 파일의 정보를 받아오는 함수

### 헤더 정보
---
```c
#include <sys/types.h>
#include <sys/stat.h>
#include <unistd.h>
```

### st_size 프로퍼티
---
파일의 사이즈를 비교하기 위해서는 st_size 프로퍼티를 사용하면 된다.
```c
off_t st_size; /* total size, in bytes */
```

### st_blocks 프로퍼티
---
파일의 블럭 크기를 비교하기 위해서는 st_blocks 프로퍼티를 사용하면 된다.
```c
blkcnt_t st_blocks; /* number of 512B blocks allocated */
```