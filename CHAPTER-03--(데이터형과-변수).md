## 데이터형과 변수
* 1번 문제
>> 정사각형의 넓이와 둘레를 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b, c;

	printf("한 변의 길이 ?");
	scanf_s("%d", &a);

	b = a * a;
	c = 4 * a;

	printf("정사각형의 넓이: %d\n", b);
	printf("정사각형의 둘레:%d ", c);
}
```
* 2번 문제
>> 직사각형의 넓이와 둘레를 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b;

	printf("가로의 길이? \n");
	scanf_s("%d", &a);
	printf("세로의 길이? \n");
	scanf_s("%d", &b);

	printf("직사각형의 넓이:  %d\n", a * b);
	printf("직사각형의 둘레:  %d\n", 2 * (a + b));
}
```
* 3번 문제
>> 위치 에너지를 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a, b;

	printf("질량(kg)? ");
	scanf_s("%f", &a);
	printf("높이(m)? ");
	scanf_s("%f", &b);

	printf("위치에너지: %f J", 9.8 * a * b);
}
```
* 4번 문제
>> 일의 양을 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a, b;

	printf("힘(N)? ");
	scanf_s("%f", &a);
	printf("높이(m)? ");
	scanf_s("%f", &b);

	printf("일의 양: %.2f J", a * b);
}
```
* 5번 문제
>> 길이를 인치(inch)로 입력받아 센티미터(cm)로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("길이(inch)? ");
	scanf_s("%f", &a);

	printf("%f inch = %f cm", a, 2.54 * a);
}
```
* 6번 문제
>> 면적을 제곱미터(m^2)로 입력받아 몇 평인지 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("아파트의 면적(제곱미터)? ");
	scanf_s("%f", &a);

	printf("%.2f 제곱미터 = %.2f 평", a, 0.3025 * a);
}
```
* 7번 문제
>> 실수 값을 입력받아 그 값의 제곱과 세제곱을 지수표기 방법으로 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("실수? ");
	scanf_s("%f", &a);
	printf("제곱: %e\n", a * a);
	printf("세제곱: %e\n", a * a * a);
}
```
* 8번 문제
>> 길이를 야드(yd)로 입력받아 미터(m)로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("길이(yd)? ");
	scanf_s("%f", &a);
	printf("%.0f yd = %f m", a, 0.9144 * a);
}
```
* 9번 문제
>> 무게를 파운드(lb)로 입력받아 킬로그램(kg)으로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;
	printf("무게(1d)? ");
	scanf_s("%f", &a);
	printf("%.0f ld = %f kg", a, 0.45359237 * a);
}
```
* 10번 문제
>> 원/달러 환율과 달러를입력받아 몇 원인지 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a, b;
	printf("USD? ");
	scanf_s("%f", &a);
	printf("원/달러 환율? ");
	scanf_s("%f", &b);
	printf("USD %.2f = KRW %.2f", a, a * b);
}
```
* 11번 문제
>> 원/달러 환율과 원화를 입력받아 몇 달러인지 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a, b;
	printf("KRW? ");
	scanf_s("%f", &a);
	printf("원/달러 환율? ");
	scanf_s("%f", &b);
	printf("KRW %.0f = USD %.2f", a, a / b);
}
```