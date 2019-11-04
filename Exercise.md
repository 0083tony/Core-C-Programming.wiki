* p66-8
>> 소스 코드 내용 중에서 생략 가능한 부분을 수정
```
[원본]

// test.c
#include <stdio.h>
int main(void) {
	int num;
	num = 10;
	printf("num = %d\n", num);

	return 0;
}
```
```
[수정]

#include <stdio.h>
int main() {
	int num;
	num = 10;
	printf("num = %d\n", num);
}
```