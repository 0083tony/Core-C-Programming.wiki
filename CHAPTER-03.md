## 데이터형과 변수
* 1번 문제
>> 정사각형의 넓이와 둘레를 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	int i;

	printf("한 변의 길이 ? ");
	scanf_s("%d", &i);

	// printf문 안에서 연산 가능
	printf("정사각형의 넓이: %d\n", i * i);
	printf("정사각형의 둘레: %d ", i * 4);

	return 0;
}
```
```
[실행 결과]

한 변의 길이 ? 6
정사각형의 넓이: 36
정사각형의 둘레: 24
```
* 2번 문제
>> 직사각형의 넓이와 둘레를 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b;

	printf("가로의 길이? ");
	scanf_s("%d", &a);
	printf("세로의 길이? ");
	scanf_s("%d", &b);

	// printf문 안에서 연산 가능
	printf("직사각형의 넓이: %d\n", a * b);
	printf("직사각형의 둘레: %d\n", 2 * (a + b));

	return 0;
}
```
```
[실행 결과]

가로의 길이? 10
세로의 길이? 20
직사각형의 넓이: 200
직사각형의 둘레: 60
```
* 3번 문제
>> 위치 에너지를 구하는 프로그램
```
##include<stdio.h>
int main(void) {
	float a, b;

	printf("질량(kg)? ");
	scanf_s("%f", &a);
	printf("높이(m)? ");
	scanf_s("%f", &b);

	// printf문 안에서 연산 가능
	printf("위치에너지: %f J", 9.8 * a * b);

	return 0;
}
```
```
[실행 결과]

질량(kg)? 10
높이(m)? 5
위치에너지: 490.000000 J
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

	// printf문 안에서 연산 가능, %.2f == 소수점 둘째 자리에서 반올림
	printf("일의 양: %.2f J", a * b);

	return 0;
}
```
```
[실행 결과]

힘(N)? 5
높이(m)? 3
일의 양: 15.00 J
```
* 5번 문제
>> 길이를 인치(inch)로 입력받아 센티미터(cm)로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("길이(inch)? ");
	scanf_s("%f", &a);

	// printf문 안에서 연산 가능
	printf("%f inch = %f cm", a, 2.54 * a);

	return 0;
}
```
```
[실행 결과]

길이(inch)? 10
10.000000 inch = 25.400000 cm
```
* 6번 문제
>> 면적을 제곱미터(m^2)로 입력받아 몇 평인지 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("아파트의 면적(제곱미터)? ");
	scanf_s("%f", &a);

	// pritnf문 안에서 연산 가능, %.2f == 소수점 둘째 자리에서 반올림
	printf("%.2f 제곱미터 = %.2f 평", a, 0.3025 * a);

	return 0;
}
```
```
[실행 결과]

아파트의 면적(제곱미터)? 113
113.00 제곱미터 = 34.18 평
```
* 7번 문제
>> 실수 값을 입력받아 그 값의 제곱과 세제곱을 지수표기 방법으로 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("실수? ");
	scanf_s("%f", &a);

	// %e == 지수 표기법 출력
	printf("제곱: %e\n", a * a);
	printf("세제곱: %e\n", a * a * a);

	return 0;
}
```
```
[실행 결과]

실수? 3.0e-1
제곱: 9.000000e-02
세제곱: 2.700000e-02
```
* 8번 문제
>> 길이를 야드(yd)로 입력받아 미터(m)로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("길이(yd)? ");
	scanf_s("%f", &a);

	// %.0f == 소수점 표기 x
	printf("%.0f yd = %f m", a, 0.9144 * a);

	return 0;
}
```
```
[실행 결과]

길이(yd)? 100
100 yd = 91.440000 m
```
* 9번 문제
>> 무게를 파운드(lb)로 입력받아 킬로그램(kg)으로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;

	printf("무게(ld)? ");
	scanf_s("%f", &a);

	// %.0f == 소수점 표기x
	printf("%.0f ld = %f kg", a, 0.45359237 * a);

	return 0;
}
```
```
[실행 결과]

무게(ld)? 5
5 ld = 2.267962 kg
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

	// %.2f == 소수점 둘째 자리까지 출력
	printf("USD %.2f = KRW %.2f", a, a * b);

	return 0;
}
```
```
[실행 결과]

USD? 150
원/달러 환율? 1193
USD 150.00 = KRW 178950.00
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

	// %.0f == 소수점 0번 자리 까지 출력, %.2f == 소수점 둘째 자리까지 출력
	printf("KRW %.0f = USD %.2f", a, a / b);

	return 0;
}
```
```
[실행 결과]

KRW? 50000
원/달러 환율? 1191
KRW 50000 = USD 41.98
```