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
[정답]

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
[정답]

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
[정답]

#include <stdio.h>

int main(void) {
	float pi = 3.141592;
	printf("pi = %.2f\n", pi);

	return 0;
}
```
* p68-14
>> 프로그램의 실행결과를 보고 소스 코드의 빈칸을 작성
```
[원본]

#include <stdio.h>

int main(void) {
	int hour, minute;
	hour = 9;
	minute = 0;
	printf("현재시간 _____:_____\n", hour, minute);

	return 0;
}
```
```
[실행 결과]

현재시간 09:00
```
```
[정답]

#include <stdio.h>

int main(void) {
	int hour, minute;
	hour = 9;
	minute = 0;
	printf("현재시간 %02d:%02d\n", hour, minute);

	return 0;
}
```
* p69-19
>> 문자열을 입력받아서 출력하는 프로그램의 빈칸을 작성
```
[원본]

// test.c
#include _____

int main(void) {
	char str[20];
	scanf_s("%s", _____);
	printf("str = _____\n", str);

	return 0;
}
```
```
[정답]

// test.c
#include <stdio.h>

int main(void) {
	char str[20];
	scanf_s("%s", str, 20);
	printf("str = %s\n", str);

	return 0;
}
```