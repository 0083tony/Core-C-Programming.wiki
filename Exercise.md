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
* p66-9
>> 소스 코드에서 잘못된 부분을 찾아 수정
```
[원본]

// test.c
#include <stdio.h>

int Main(void) {
	float sum;
	sum = 1.23 + 45.6;
	printf("sum = %f\n", sum);

	return 0;
}
```
```
[수정]

// test.c
#include <stdio.h>

int main(void) { //Main ->  main
	float sum;
	sum = 1.23 + 45.6;
	printf("sum = %f\n", sum);

	return 0;
}
```