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

int main(void) { // Main ->  main
	float sum;
	sum = 1.23 + 45.6;
	printf("sum = %f\n", sum);

	return 0;
}
```
* p67-13
>> 프로그램의 실행결과를 보고 소스 코드의 빈칸에 들어갈 코드를 작성
```
[원본]

#include <stdio.h>

int main(void) {
	float pi = 3.141592;
	printf("pi = __________\n", pi);

	return 0;
}
```
```
[실행 결과]

pi = 3.14
```
```
[수정]

#include <stdio.h>

int main(void) {
	float pi = 3.141592;
	printf("pi = %.2f\n", pi);

	return 0;
}
```