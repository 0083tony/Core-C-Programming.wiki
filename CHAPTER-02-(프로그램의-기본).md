## 프로그램의 기본

* 1번 문제
>> printf문은 한번만 사용해 여러 문장을 출력
```
#include <stdio.h>
int main()
{
	printf("int main(void)\n {\n \treturn 0; \n }\n");
}
```

* 2번 문제
>> 문자열과 실수를 입력받아 출력
```
#include <stdio.h>
int main()
{
	char name[20];
	float x; 

	printf("이름: ");
	scanf_s("%s", name, 20);

	printf("학점: ");
	scanf_s("%f", &x);


	printf("%s의 학점은 %f입니다.\n", name, x);

	return 0;
}
```
* 3번 문제
>> 여러 정수를 입력받아 각각 출력
```
#include <stdio.h>
int main(void)
{
	int x, y, z;


	printf("연? "); 
	scanf_s("%d", &x);

	printf("월? ");
	scanf_s("%d", &y);

	printf("일? ");
	scanf_s("%d", &z);



	printf("입력한 날짜는 %d년 %d월 %d일 입니다.", x, y, z);
}
```
* 4번 문제
>>  정수의 정밀도를 설정해 출력
```
#include<stdio.h>
int main()
{
	int x, y, z;

	printf("시? ");
	scanf_s("%d", &x);

	printf("분? ");
	scanf_s("%d", &y);

	printf("초? ");
	scanf_s("%d", &z);

	printf("입력한 시간은 %02d:%02d:%02d", x, y, z);
}
```
* 5번 문제
>> 실수를 입력받아 원하는 소수점까지만 출력
```
#include<stdio.h>
int main()
{
	float x;

	printf("몸무게? ");
	scanf_s("%f", &x);

	printf("입력한 몸무게는 %.2fKG입니다.", x);

	return 0;
}
```
* 6번 문제
>> 문자를 입력받아 출력
```
#include<stdio.h>
int main()
{
	char size;

	printf("옷 사이즈(S,M,L)?");
	scanf_s("%c", &size, 20);

	printf("%c 사이즈를 선택했습니다.", size);

	return 0;
}
```
* 7번 문제
>> 문자와 정수를 입력받아 출력
```
#include<stdio.h>
int main()
{
	char ch;
	int num;

	printf("커피 사이즈 S,T,G 와 수량??");
	scanf_s("%c %d", &ch, 10, &num);

	printf("%c 사이즈 %d잔을 주문.", ch, num);

	return 0;

}
```
* 8번 문제
>> 실수를 입력받아 덧셈 뺄셈
```
#include<stdio.h>
int main()
{
	float x, y;

	printf("실수 2개?");
	scanf_s("%f %f", &x, &y);

	printf("%f + %f = %f\n", x, y, x + y);
	printf("%f - %f = %f\n", x, y, x - y);

	return 0;
}
```
* 9번 문제
>> 16진수를 입력받아 10진수 출력
```
#include<stdio.h>
int main()
{
	int x;

	printf("16진수 정수?");
	scanf_s("%x", &x);

	printf("16진수 %x는 10진수로 %d입니다.", x, x);

	return 0;
}
```
* 10번 문제
>> 8진수, 10진수, 16진수 중 한가지를 입력받아 8진수, 10진수, 16진수로 출력
```
#include<stdio.h>
int main()
{
	int x;

	printf("8진수로 입력하려면  012, 16진수로 입력하려면 0x12처럼 입력하시오.\n");
	printf("정수??");
	scanf_s("%i", &x); // 8,10,16진수 3가지 방법으로 input가능.

	printf("8진수: %o\n", x); // %o 8진정수 출력
	printf("10진수: %d\n", x); // %d 10진정수 출력
	printf("16진수: %x\n", x); // %x 16진정수 출력

	return 0;
}
```
* 11번 문제
>> 원하는 소수점 자릿수까지 출력
```
#include<stdio.h>
int main()
{
	float x;
	x = 3.13159265;

	printf("pi =  %.2f\n", x); // %.2f 는 소수점 아래 2자리만 표시함
	printf("pi =  %.4f\n", x);
	printf("pi =  %.6f\n", x);
	printf("pi =  %.8f\n", x);
	printf("pi =  %e\n", x); // %e는 지수 출력

	return 0;
}
```
* 12번 문제
>> 3가지 문자열을 입력받아 출력
```
#include<stdio.h>
int main()
{
	char x[30], y[30], z[30];

	printf("이름? ");
	scanf_s("%s", x, 30);

	printf("학과? ");
	scanf_s("%s", y, 30);

	printf("학번? ");
	scanf_s("%s", z, 30);

	printf("===================================\n");
	printf("이름: %s\n", x);
	printf("학과: %s\n", y);
	printf("학번: %s\n", z);
	printf("===================================");

	return 0;
}
```