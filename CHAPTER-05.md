## 제어문
* 1번 문제
>> 점의 좌표(x, y)를 입력받아 스크린 상의선택 영역 내의 점인지 검사하는 프로그램
```
#include<stdio.h>
int main(void) {
	int l, t, r, b;
	int x, y;
	   	
	printf("선택 영역의 좌상단점 (left, top)? ");
	scanf_s("%d %d", &l, &t);
	printf("선택 영역의 우하단점 (right, botton)? ");
	scanf_s("%d %d", &r, &b);

	printf("점의 좌표 (x, y)");
	scanf_s("%d %d", &x, &y);

	if (l <= x && x <= r && t <= y && y <= b) {
		printf("직사각형 모양의 선택 영역 내의 점입니다.");
	}
	else {
		printf("직사각형 모양의 선택 영역 안이 아닙니다.");
		return 0;
	}
}
```
```
[실행 결과]


```
* 2번 문제
>> 이차원 평면에 있는 점의 좌표 (x, y)를 입력받아 어느 사분면의 점인지 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	int x, y;

	printf("점의 좌표 (x, y)? ");
	scanf_s("%d %d", &x, &y);

	if (x > 0 && y > 0) {
		printf("\n1사분면에 있습니다.");
	}
	if (x < 0 && y > 0) {
		printf("\n2사분면에 있습니다.");
	}
	if (x < 0 && y < 0) {
		printf("\n3사분면에 있습니다.");
	}
	if (x > 0 && y < 0) {
		printf("\n4사분면에 있습니다.");
	}
}
```
```
[실행 결과]


```
* 3번 문제
>> 거스름돈의 금액을입력받아 오만원, 만원, 천원, 백원, 십원짜리가 각각 몇 개 필요한지 구해서 출력 (십원 미만 단위는 절사한다.)
```
#include<stdio.h>
int main(void) {
	int n;
	int a, b, c, d, e, f;

	printf("거스름돈? ");
	scanf_s("%d", &n);

	n = n - n % 10;

	printf("거스름돈 (10원미만 절사): %d\n", n);

	if (n / 50000 >= 1) {
		a = n / 50000;
		n = n - 50000 * a;
		printf("50000원 %d장 \n", a);
	}
	if (n / 10000 >= 1) {
		b = n / 10000;
		n = n - 10000 * b;
		printf("10000원 %d장 \n", b);
	}
	if (n / 5000 >= 1) {
		c = n / 5000;
		n = n - 5000 * c;
		printf("5000원  %d장 \n", c);
	}
	if (n / 1000 >= 1) {
		d = n / 1000;
		n = n - 1000 * d;
		printf("1000원  %d장 \n", d);
	}
	if (n / 100 >= 1) {
		e = n / 100;
		n = n - 100 * e;
		printf("100원   %d장 \n", e);
	}
	if (n / 10 >= 1) {
		f = n / 10;
		n = n - 10 * f;
		printf("10원    %d장 \n", f);
	}
	
	return 0;
}
```
```
[실행 결과]


```
* 4번 문제
>> 연도를 입력받아 윤년인지 검사하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a;

	printf("연도? ");
	scanf_s("%d", &a);

	if (a % 400 == 0) {
		printf("%d년은 윤년입니다.", a);
	}
	if (a % 4 == 0 && a % 100 != 0) {
		printf("%d년은 윤년입니다.", a);
	}
	else {
		printf("%d년은 윤년이 아닙니다.", a);
		return 0;
	}
}
```
```
[실행 결과]


```
* 5번 문제
>> 온도를 입력받아 섭씨 온도는 화씨 온도로, 화씨 온도는섭씨 온도로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;
	char b;

	printf("온도? ");
	scanf_s("%f %c", &a, &b, 20);

	if (b == 'c' || b == 'C') {
		printf("%.2f C ==> %.2f F ", a, a * 9 / 5 + 32);
	}
	if (b == 'f' || b == 'F') {
		printf("%.2f F ==> %.2f C ", a, (a - 32) * 5 / 9);
	}
}
```
```
[실행 결과]


```
* 6번 문제
>> 면적을 입력받아 평은 제곱미터로, 제곱미터는 평으로 변환하는 프로그램
```
#include<stdio.h>
int main(void) {
	float a;
	char b;

	printf("넓이? ");
	scanf_s("%f %c", &a, &b, 20);

	if (b == 'm') {
		printf("%.2f 제곱미터 == %.2f 평 ", a, 0.3025 * a);
	}
	else {
		printf("%.2f 평 ==> %.2f 제곱미터 ", a, 3.305785 * a);
	}
}
```
```
[실행 결과]


```
* 7번 문제
>> 월 사용량을 입력받아 전기요금을 계산하는 프로그램을 작성하시오.

기본 요금: 

200kWh 이하 사용 = 910원 // 201~400kWh 사용 =  1,600원 // 400kWh 초과 사용 = 7,300원

전력량 요금(원/kWh): 

처음 200kWh 까지 = 93.3원 // 다음 200kWh 까지 = 187.9원 // 400kWh 초과 = 280.6원
```
#include<stdio.h>
int main(void) {
	int kwh;
	float a = 0, b = 0;

	printf("월 사용량 (kwh)? ");
	scanf_s("%d", &kwh);

	if (kwh < 201) {
		a = 910;
		b = 93.3 * kwh;
	}
	if (200 < kwh< 401) {
		a = 1600;
		b = 187.9 * (kwh - 200) + (200 * 93.3);
	}
	if (400 < kwh) {
		a = 7300;
		b = 280.6 * (kwh - 400) + (200 * 93.3) + (200 * 187.9);
	}
			
	printf("전기 요금 합계: %.0f원\n", a + b);
	printf(" - 기본 요금: %0.f원\n", a);
	printf(" -전력량요금: %0.f원\n", b);
}
```
```
[실행 결과]


```
* 8번 문제
>> 입력은 10진수, 8진수, 16진수로 받고, 연산의 결과는 16진수로 출력하는 비트 연산 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b;
	char c;

	printf("비트 연산식? ");
	scanf_s("%i %c %i", &a, &c, 20, &b);

	if (c == '&') {
		printf("%X & %X = %X", a, b, a & b);
		return 0;
	}
	if (c == '|') {
		printf("%X | %X = %X", a, b, a | b);
		return 0;
	}
	if (c == '^') {
		printf("%X ^ %X = %X", a, b, a ^ b);
		return 0;
	}
	
}
```
```
[실행 결과]


```
* 9번 문제
>> 햄버거 가게의 계산서 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b, c;
	int set;

	printf("[햄버거 4000원, 감자튀김 2000원, 콜라 1500원, 세트 6500원]\n");
	printf("햄버거 개수? ");
	scanf_s("%d", &a);
	printf("감자튀김 개수? ");
	scanf_s("%d", &b);
	printf("콜라 개수? ");
	scanf_s("%d", &c);

	if (a <= b) {
		if (a <= c) {
			set = a;
		}
	}
	if (b <= a) {
		if (b <= c) {
			set = b;
		}
	}
	if (c <= a) {
		if (c <= b) {
			set = c;
		}
	}
	
	printf("\n\n상품명		단가	수량	금액\n");

	if (set != 0) {
		printf("세트		6500	 %d	%d\n", set, 6500 * set);
	}
	if (a - set!= 0) {
		printf("햄버거		4000	 %d	%d\n", a - set, 4000 * (a - set));
	}
	if (b - set != 0) {
		printf("감자튀김	2000	 %d	%d\n", b - set, 2000 * (b - set));
	}
	if (c - set != 0) {
		printf("감자튀김	2000	 %d	%d\n", c - set, 1500 * (c - set));
	}
	printf("\n-------------------------------------\n\n합계				%d\n", 6500 * set + 4000 * (a - set) + 2000 * (b - set) + 1500 * (c - set));

}
```
```
[실행 결과]


```
* 10번 문제
>> 금액과 절사 단위를 입력받아 절사 기능을 처리하는 프로그램
```
#include<stdio.h>
#include<math.h>
int main(void) {
	int a, b;
	
	printf("금액? ");
	scanf_s("%d", &a);
	printf("절사단위 (10의 지수승)?");
	scanf_s("%d", &b);

	b = pow(10, b);
	a = a - (a % b);

	printf("금액(%d 미만 절사): %d", b, a);

}
```
```
[실행 결과]


```
* 11번 문제
>> 32비트 크기의 데이터(부호 없는 정수형)에 대해서 0~31번째 비트 각각 하나만 1인 값을 구해서 16진수와 10진수로 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	unsigned int ui;
	int i = 1;

	for (ui = 0; ui <= 31; ui++) {
		printf("%d번 비트만 1인 값: %08x %d\n", ui, i << ui, i << ui);
	}
}
```
```
[실행 결과]


```
* 12번 문제
>> 원금과 연 이율(%)을 입력받아 1 ~ 10년 동안 연복리로 이자를 구해서 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	double a, b;
	int i;

	printf("원금? ");
	scanf_s("%lf", &a);
	printf("연이율(%%)? ");
	scanf_s("%lf", &b);

	double ir = a;

	for (i = 1; i < 11; ++i) {
		ir = ir * (1 + (b / 100));
		printf("%d년째 이자: %.2lf, 원리합계: %.2lf\n", i, ir, ir + a);
	}
}
```
```
[실행 결과]


```
* 13번 문제
>> ASCII 코드를  이용해서 문자를 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	int ASCII;

	for (ASCII = 32; ASCII < 127; ASCII++) {
		printf("%c ", ASCII);
	}
}
```
```
[실행 결과]


```
* 14번 문제
>> 시작 지점에서 종료 지점까지의 소요 시간을 분으로 입력받고, 주행 거리를 km로 입력받아서 평균 속력이 100 km/h 이상이면 과속이라고 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b, c;

	printf("구간 단속 소요 시간 (분)? ");
	scanf_s("%d", &a);
	printf("구간 단속 주행 거리 (km)? ");
	scanf_s("%d", &b);
	
	c = (60 / a) * b;

	printf("평균 속력은 %d km/h입니다. ", c);
	if (c > 99) {
		printf("구간 단속 과속입니다.");
	}
	else {
		printf("구간 단속 과속이 아닙니다.");
	}
}
```
```
[실행 결과]


```
* 15번 문제
>> 아르바이트비를 계산하는 앱을 작성하시오. 시급과 일일 근무 시간,한달 근무 일수, 세금 적용 여부를 입력받아 예상 월급이 얼마인지 출력하시오. 세금 적용 여부는 미적용, 4대보험 공제 8.41%, 소득세 공제 3.3% 중 하나를 선택할 수 있게 한다.
```
#include<stdio.h>
int main(void) {
	int a, b, c, d;
	int pay = 0;
	
	printf("시간당 급여? ");
	scanf_s("%d", &a);
	printf("일일 근무 시간? ");
	scanf_s("%d", &b);
	printf("일일 근무 일수? ");
	scanf_s("%d", &c);
	printf("세금 적용 여부 0:미적용, 1:4대보험공제(8.41%), 2:소득공제(3.3%)? ");
	scanf_s("%d", &d);

	if (d > 2) {
		printf("0,1,2 세가지 중 한가지를 입력하세요.");
		return 0;
	}
	if (d == 0) {
		pay = a * b * c;
		printf("예상 월급여: %d\n", pay);
		return 0;
	}
	if (d == 1) {
		pay = a * b * c * 0.9159;
		printf("예상 월급여: %d\n", pay);
		return 0;
	}
	if (d == 2) {
		pay = a * b * c * 0.967;
		printf("예상 월급여: %d원\n", pay);
		return 0;
	}
}
```
```
[실행 결과]


```
* 16번 문제
>> 정수의 배수를 구해서 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	int a, b;

	printf("양의 정수? ");
	scanf_s("%d", &a);
	printf("배수의 개수? ");
	scanf_s("%d", &b);

	for (int i = 1; i <= b; i++) {
		printf("%d ", a * i);
	}
}
```
```
[실행 결과]


```
* 17번 문제
>> 주차 시간을 분으로 입력받아서 주차 요금을 계산해서 출력하는 프로그램을 작성하시오. 주차 요금은 최초 30분은 2000원, 그 이후는 10분당 1000원씩으로 계산하며, 하루 최대 25000원을 넘을 수 없다. 주차 시간은 24시간을 넘을 수는 없다고 가정
```
#include<stdio.h>
int main(void) {
	int a, b = 0;

	printf("주차 시간(분)? ");
	scanf_s("%d", &a);

	if (a > 1440) {
		printf("주차 시간은 24시간을 넘을 수 없다.");
		return 0;
	}
	if (a < 31) {
		printf("주차 요금: 2000원\n");
		return 0;
	}
	else if (a > 30) {
		b = 2000 + (a - 30) / 10 * 1000;
	}
	if (b > 25000) {
		printf("주차 요금: 25000원\n");
	}
	else {
		printf("주차 요금: %d원\n", b + 1000);
		return 0;
	}
}
```
```
[실행 결과]


```
* 18번 문제
>> 17번의 주차 요금 정산 프로그램을 주차 시간에 0이 입력될 때까지 반복 수행하도록 수정하시오.
```
#include<stdio.h>
int main(void) {
	int a, b = 0;

	for (;;) {
		printf("주차 시간(분)? ");
		scanf_s("%d", &a);

		if (a > 1440) {
			printf("주차 시간은 24시간을 넘을 수 없다.\n");
			
		}
		if (a < 31) {
			printf("주차 요금: 2000원\n");
			
		}
		else if (1440 > a > 30) {
			b = 2000 + (a - 30) / 10 * 1000;
		}
		if (a <1440 && a > 260) {
			printf("주차 요금: 25000원\n");
		}
		else if (1440 > a > 30) {
			printf("주차 요금: %d원\n", b + 1000);
			
		}
		if (a == 0) {
			break;
		}
	}
}
```
```
[실행 결과]


```