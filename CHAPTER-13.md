## 전처리기와 분할 컴파일
* 1번 문제
>> low byte와 high byte로 워드(2byte) 크기의 데이터를 만드는 함수 매크로와 low word와 high word로 더블워드(4byte) 크기의 데이터를 만드는 함수 매크로 프로그래밍
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
typedef unsigned char BYTE; // BYTE를 unsigned char로 정의
typedef unsigned  short WORD; // WORD를 unsigned  short로 정의
typedef unsigned long DWORD; // DWORD를 unsigned long로 정의
#define MAKEWORD(x,y) ((BYTE)x|(WORD)y<<8)// y를 왼쪽으로 8번 쉬프트 연산
#define MAKEDWORD(x,y) ((WORD)x|(DWORD)y<<16)// y를 왼쪽으로 16번 쉬프트 연산
// winsock2.h 함수에 포함된 MAKEWORD로도 간단하게 구현가능
int main(void) {
	short a, b, c, d;

	printf("low and high byte? ");
	scanf("%hi %hi", &a, &b);
	printf("WORD data: %x\n", MAKEWORD(b, a));

	printf("low and high byte? ");
	scanf("%hi %hi", &c, &d);
	printf("WORD data: %x\n", MAKEWORD(d, c));

	printf("DWORD data: %x\n", MAKEDWORD(MAKEWORD(d, c), MAKEWORD(b, a)));
	return 0;
}
```
```
[실행 결과]

low and high byte? 0x12 0x34
WORD data: 1234
low and high byte? 0x56 0x78
WORD data: 5678
DWORD data: 12345678
```
* 2번 문제
>> 크기가 10인 int 배열을 특정 값으로 채우는 함수 매크로 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
// 크기가 10인 배열에 N이라는 값을 채운다.
#define FILL_ARRAY(arr,size,value) for(int i=0;i<size;i++){arr[i]=value;}

// 배열에 저장된 값을 출력한다. 배열의 크기 10만큼 반복
#define PRINT_ARRAY(arr,size) printf("[N]"); for(int i=0;i<size;i++){printf("%3d",arr[i]);}
int main(void) {
	int N, arr[10];

	printf("정수 배열의 초기값? ");
	scanf("%d", &N);
	FILL_ARRAY(arr, 10, N);
	PRINT_ARRAY(arr, 10);
	return 0;
}
```
```
[실행 결과]

정수 배열의 초기값? 17
[N] 17 17 17 17 17 17 17 17 17 17
```
* 3번 문제
>> 2번 문제의 함수 매크로에 실수나 문자가 배열의 value로 주어져도 출력이 가능하게 수정
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
// 크기가 10인 배열에 N이라는 값을 채운다.
#define FILL_ARRAY(arr,size,value) for(int i=0;i<size;i++){arr[i]=value;}

// 배열의 이름이 Xrr이면 실수로 출력 Yrr이면 문자로 출력
#define PRINT_ARRAY(arr,size) if (#arr=="Xrr"){printf("[N]"); for(int i=0;i<size;i++){printf(" %.1f ",arr[i]);}}if (#arr=="Yrr"){printf("[N]"); for(int i=0;i<size;i++){printf("%2c ",arr[i]);}}

int main(void) {
	float Xrr[10];
	char Yrr[10];
	float X;
	char Y;
	
	printf("실수 배열의 초기값? ");
	scanf("%f", &X);
	FILL_ARRAY(Xrr, 10, X);
	PRINT_ARRAY(Xrr, 10);

	getchar();
	printf("\n문자 배열의 초기값? ");
	scanf("%c", &Y);
	FILL_ARRAY(Yrr, 10, Y);
	PRINT_ARRAY(Yrr, 10);
	return 0;
}
```
```
[실행 결과]

실수 배열의 초기값? 1.0
[N] 1.0  1.0  1.0  1.0  1.0  1.0  1.0  1.0  1.0  1.0
문자 배열의 초기값? A
[N] A  A  A  A  A  A  A  A  A  A
```
* 4번 문제
>> 직사각형의 면적을 구하는 함수 매크로와 원의 면적을 구하는 함수 매크로를 사용한 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#define PI 3.141592 // PI를 3.141592로 정의
#define AREA_RECT(w,h) ((w)*(h))
#define AREA_CIRCLE(r) ((r)*PI)
#include <stdio.h>
int main(void) {
	int i;
	int w, h, r;

	// 무한 루프
	for (;;) {
		printf("도형의 종류(1.직사각형  2.원  0.종료)? ");
		scanf("%d", &i);

		// 0이 입력되면 무한 루프를 빠져나감
		if (i == 0) {
			printf("프로그램을 종료합니다.\n");
			break;
		}
		// 1이 입력되면 AREA_RECT 매크로 함수를 실행
		if (i == 1) {
			printf("가로 세로? ");
			scanf("%d %d", &w, &h);
			printf("면적: %d\n", AREA_RECT(w, h));
		}
		// 2가 입력되면 AREA_CIRCLE 매크로 함수를 실행
		if (i == 2) {
			printf("반지름? ");
			scanf("%d", &r);
			printf("면적: %lf\n", AREA_CIRCLE(r));
		}
		// 2보다 큰 값이 들어오면 실행
		else if (i > 2) {
			printf("0~2 사이의 숫자를 입력해 주세요!!\n");
		}
	}
}
```
```
[실행 결과]

도형의 종류(1.직사각형  2.원  0.종료)? 1
가로 세로? 10 30
면적: 300
도형의 종류(1.직사각형  2.원  0.종료)? 2
반지름? 100
면적: 314.159200
도형의 종류(1.직사각형  2.원  0.종료)? 0
프로그램을 종료합니다.
```
* 5번 문제
>> RGB 값을 입력받아서 각각의 Red, Green, Blue의 값을 추출하는 함수 프로그램
```
typedef unsigned char BYTE;
#define _CRT_SECURE_NO_WARNINGS
// 쉬프트 연산으로 RGB값 추출
#define GET_RED(color) (BYTE)((color)>>16)
#define GET_GREEN(color) (BYTE)((color)>>8)
#define GET_BLUE(color) (BYTE)(color)
#include <stdio.h>
int main(void) {
	int color;

	printf("RGB 색상(0x123456으로 입력)? ");
	scanf("%i", &color);
	printf("RGB %X의 Red: %d, Green: %d, Blue: %d\n", color, GET_RED(color), GET_GREEN(color), GET_BLUE(color));
}
```
```
[실행 결과]

RGB 색상(0x123456으로 입력)? 0xff0080
RGB FF0080의 Red: 255, Green: 0, Blue: 128
```
* 6번 문제
>> RGB 값을 입력받아 RGB 값의 보색을 구하는 매크로 함수 프로그램
```
typedef unsigned char BYTE;
#define _CRT_SECURE_NO_WARNINGS
// 쉬프트 연산으로 RGB값 추출
#define GET_RED(color) (BYTE)((color)>>16)
#define GET_GREEN(color) (BYTE)((color)>>8)
#define GET_BLUE(color) (BYTE)(color)
// r,g,b값의 보색을 입력받아 비트 연산으로 RGB값 생성
#define MAKE_RGB(r,g,b) ((BYTE)(r) << 16) | ((BYTE)(g) << 8) | (BYTE)(b)
#include <stdio.h>
int main(void) {
	int color;
	int r, g, b;

	printf("RGB 색상(0x123456으로 입력)? ");
	scanf("%i", &color);

	// 255에 r,g,b값을 빼서 보색을 구한다.
	r = 255 - GET_RED(color);
	g = 255 - GET_GREEN(color);
	b = 255 - GET_BLUE(color);

	// %06X를 사용해 Red의 보색이 00 이라도 출력이 나오게 한다.
	printf("RGB %X의 보색: %06X", color, MAKE_RGB(r,g,b));
}
```
```
[실행 결과]

RGB 색상(0x123456으로 입력)? 0xff0080
RGB FF0080의 보색: 00FF7F
```
* 7번 문제
>> 명령 프롬프트에서 실행 가능한 계산기 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <stdlib.h>// Argc, Argv, atoi()함수
int main(int argc, char* argv[]) {
	char ch = *argv[2];
	// 문자형을 정수형으로 변환 argv[0] = C:\User\0083>C:\Users\0083\source\repos\Project\Debug\000.exe
	int num1 = atoi(argv[1]);
	int num2 = atoi(argv[3]);

	switch (ch) {
	case'+':
		printf("%d + %d = %d\n", num1, num2, num1 + num2);
		break;
	case'-':
		printf("%d - %d = %d\n", num1, num2, num1 - num2);
		break;
	case'*':
		printf("%d * %d = %d\n", num1, num2, num1 * num2);
		break;
	case'/':
		if (num1 == 0) {
			printf("0을 나누는 것은 불가능 합니다.\n");
			break;
		}
		else {
			printf("%d / %d = %d\n", num1, num2, num1 / num2);
			break;
		}
	case'%':
		printf("%d %% %d = %d\n", num1, num2, num1 % num2);
		break;
	default:
		printf("올바른 수식을 입력하세요.\n");
		break;
	}
}
```
```
[실행 결과]

C:\Users\0083\source\repos\Project\Debug\000.exe 50 + 5
50 + 5 = 55
```
* 8번 문제
>> 명령행 인자를 사용해 텍스트 파일의 내용을 줄 번호와 함께 출력하는 프로그램
```
README.txt

This is text file for input test.
This file contains multiple lines of text.
The program displays the content of file with line number.
```
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <string.h>// strlen() 함수
#include <stdlib.h>// Argc,Argv
#define SIZE 300

int main(int argc, char** argv) {
	const char* text_filename = argv[1];
	char text_contents[SIZE];
	int count = 1;

	FILE* fp = fopen(text_filename, "rt");

	// 파일을 찾지못하면 파일을 닫고 종료
	if (fp == NULL) {
		printf("Not Found Error! %s\n", argv[1]);
		exit(1);
	}

	while (!feof(fp)) {
		// fgets함수는 개행문자(\n)까지 받는다 그러므로 개행문자를 NUL(\0)로 변경
		fgets(text_contents, SIZE, fp);
		if (text_contents[strlen(text_contents) - 1] == '\n')
			text_contents[strlen(text_contents) - 1] = '\0';
		printf("%3d: ", count); // 라인 번호 출력;
		puts(text_contents);
		count++;
	}
	fclose(fp);
}
```
```
[실행 결과]
(문서가 저장된 위치를 입력해야 한다.)

C:\Users\0083t>source\repos\p770-8\Debug\p770-8.exe C:\Users\0083t\source\repos\p770-8\README.txt

  1: This is text file for input test.
  2: This file contains multiple lines of text.
  3: The program displays the content of file with line number.
```
* 9번 문제
>> 두 점의 좌표를 입력받아 두 점사이의 거리를 구하고 조건부 컴파일을 사용해 실수형 좌표와 정수형 좌표를 입력 가능한 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h> // pow() 지수 함수, sqrt() 루트 함수

struct POINT {
	double x;
	double y;
};
// KEY의 값이 0일 경우에는 정수형 좌표 나머지는 실수형 좌표
#define KEY 1

void print_point(void) {
	printf("점의 좌표? ");
}
double set_point(double* x, double* y) {
	return scanf("%lf %lf", x, y);
}
double get_length(double x1, double y1, double x2, double y2) {
	// 좌표평면 위의 두 점사이의 거리는 (xy3)^2 = (xy1)^2 + (xy2)^2
	return sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
}
int main(void) {
	struct POINT P[2] = {};

#if(KEY == 0)

	for (int i = 0; i < 2; i++) {
		print_point();
		set_point(&P[i].x, &P[i].y);
	}

	printf("(%.0f,%.0f)과 (%.0f,%.0f)사이의 거리: %f", P[0].x, P[0].y, P[1].x, P[1].y, get_length(P[0].x, P[0].y, P[1].x, P[1].y));
#else

	for (int i = 0; i < 2; i++) {
		print_point();
		set_point(&P[i].x, &P[i].y);
	}

	printf("(%.2f,%.2f)과 (%.2f,%.2f)사이의 거리: %f", P[0].x, P[0].y, P[1].x, P[1].y, get_length(P[0].x, P[0].y, P[1].x, P[1].y));
#endif
	return 0;
}
```
```
[정수형 좌표 실행 결과]

점의 좌표? 3 4
점의 좌표? 0 0
(3,4)과 (0,0)사이의 거리: 5.000000
```
```
[실수형 좌표 실행 결과]

점의 좌표? 2.1 3.4
점의 좌표? 0.1 4.5
(2.10,3.40)과 (0.10,4.50)사이의 거리: 2.282542
```
* 10번 문제
>> 9번 문제의 프로그램을 분할 컴파일
```
[myheader.h]

#pragma once

#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <math.h> // pow() 지수 함수, sqrt() 루트 함수

struct POINT {
	double x;
	double y;
};

void print_point(void);
double set_point(double* x, double* y);
double get_length(double x1, double y1, double x2, double y2);

// KEY의 값이 0일 경우에는 정수형 좌표 나머지는 실수형 좌표
#define KEY 1
```
```
[point.cpp]

#include "myheader.h"

void print_point(void) {
	printf("점의 좌표? ");
}
double set_point(double* x, double* y) {
	return scanf("%lf %lf", x, y);
}
double get_length(double x1, double y1, double x2, double y2) {
	// 좌표평면 위의 두 점사이의 거리는 (xy3)^2 = (xy1)^2 + (xy2)^2
	return sqrt(pow(x2 - x1, 2) + pow(y2 - y1, 2));
}
```
```
[main.cpp]

#include "myheader.h"

int main(void) {
	struct POINT P[2] = {};

#if(KEY == 0)

	for (int i = 0; i < 2; i++) {
		print_point();
		set_point(&P[i].x, &P[i].y);
	}

	printf("(%.0f,%.0f)과 (%.0f,%.0f)사이의 거리: %f", P[0].x, P[0].y, P[1].x, P[1].y, get_length(P[0].x, P[0].y, P[1].x, P[1].y));
#else

	for (int i = 0; i < 2; i++) {
		print_point();
		set_point(&P[i].x, &P[i].y);
	}

	printf("(%.2f,%.2f)과 (%.2f,%.2f)사이의 거리: %f", P[0].x, P[0].y, P[1].x, P[1].y, get_length(P[0].x, P[0].y, P[1].x, P[1].y));
#endif
	return 0;
}
```
```
[실수 좌표 실행 결과]

점의 좌표? 1.1 2.2
점의 좌표? 3.3 4.4
(1.10,2.20)과 (3.30,4.40)사이의 거리: 3.111270
```
```
[정수 좌표 실행 결과]

점의 좌표? 1 2
점의 좌표? 3 4
(1,2)과 (3,4)사이의 거리: 2.828427
```
* 11번 문제
>> 년, 월, 일 DATE 구조체를 사용해 오늘의 날짜를 출력하는 함수, 입력받은 날짜가 공휴일인지 비교하는 함수를 만들고 조건부 컴파일을 사용해 오늘의 날짜, 비교 함수를 선택하고 출력 방식도 Jan 1 2019 또는 2019 1 1 두가지 방법으로 선택 가능한 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <time.h> //time()함수 

// 1 == yes || 0 == no
#define USE_USA_FORMAT 0

// 1 == set_as_today || 0 == is_same_date
#define TODAY_OR_SAME_DAY 0

struct DATE {
	int year;
	int month;
	int date;
};

// 오늘의 날짜를 구하는 함수
struct DATE set_as_today(void) {
	time_t t = time(NULL);
	struct tm* today = localtime(&t);
	struct DATE ti;
	ti.year = today->tm_year + 1900;
	ti.month = today->tm_mon + 1;
	ti.date = today->tm_mday;
	return ti;
}

// 달을 영문으로 출력하는 함수
void printf_date_USA(struct DATE ti) {
	char month[12][5]{
		"Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sept","Oct","Nov","Dec"
	};
	for (size_t i = 0; i < 12; i++) {
		if (ti.month == i + 1) {
			printf("%s %d %d", month[i], ti.date, ti.year);
		}
	}
}

// 입력받은 날짜와 저장 되어있는 날짜를 비교하는 함수
void is_same_date(struct DATE hld, struct DATE input) {
	// USE_USA_FORMAT == 0 이면 숫자로 년 월 달 출력
#if(USE_USA_FORMAT == 0)
	if ((hld.year == input.year) && (hld.month == input.month) && (hld.date == input.date)) {
		printf("%d/%d/%d은 공휴일 입니다.\n", input.year, input.month, input.date);
	}
	else printf("%d/%d/%d은 공휴일이 아닙니다.\n", input.year, input.month, input.date);
#endif
	// USE_USA_FORMAT == 1 이면 달을 영문으로 출력
# if(USE_USA_FORMAT == 1)
	if ((hld.year == input.year) && (hld.month == input.month) && (hld.date == input.date)) {
		printf_date_USA(input);
		printf("은 공휴일 입니다.\n");
	}
	else {
		printf_date_USA(input);
		printf("은 공휴일이 아닙니다.\n");
	}
#endif
}

int main(void) {
	struct DATE hld[2] = { 2019,1,1 }; // 공휴일 설정
	struct DATE input;
	struct DATE ti;

	// TODAY_OR_SAME_DAY == 1 일때 오늘 날짜를 출력 USE_USA_FORMAT == 1 이면 달을 영문, 0 일때는 숫자
#if(TODAY_OR_SAME_DAY == 1)
	ti = set_as_today();

#if(USE_USA_FORMAT == 1)
	printf("Today is ");
	printf_date_USA(ti);
#else
	printf("오늘은 %d/%d/%d 입니다.\n", ti.year, ti.month, ti.date);
#endif
#endif

	// TODAY_OR_SAME_DAY == 0 일때 날짜를 입력받아 비교 USE_USA_FORMAT == 1 이면 달을 영문, 0 일때는 숫자
#if(TODAY_OR_SAME_DAY == 0)
	for (;;) {
		printf("날짜(연 월 일)? ");
		scanf("%d %d %d", &input.year, &input.month, &input.date);
		if ((input.year == 0) && (input.month == 0) && (input.date == 0)) {
			break;
		}
		is_same_date(*hld, input);
	}
#endif
}
```
```
[실행 결과]

[USE_USA_FORMAT 0]
[TODAY_OR_SAME_DAY 0]

날짜(연 월 일)? 2019 1 1
2019/1/1은 공휴일 입니다.
날짜(연 월 일)? 2019 1 2
2019/1/2은 공휴일이 아닙니다.
날짜(연 월 일)? 0 0 0
```
```
[실행 결과]

[USE_USA_FORMAT 1]
[TODAY_OR_SAME_DAY 0]

날짜(연 월 일)? 2019 1 1
Jan 1 2019은 공휴일 입니다.
날짜(연 월 일)? 2019 1 2
Jan 2 2019은 공휴일이 아닙니다.
날짜(연 월 일)? 0 0 0
```
```
[실행 결과]

[USE_USA_FORMAT 0]
[TODAY_OR_SAME_DAY 1]

오늘은 2019/10/27 입니다.
```
```
[실행 결과]

[USE_USA_FORMAT 1]
[TODAY_OR_SAME_DAY 1]

Today is Oct 27 2019
```
* 12번 문제
>> 11번 문제의 프로그램을 분할 컴파일
```
[myheader.h]

#pragma once
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
#include <time.h> //time()함수 

// 1 == yes || 0 == no
#define USE_USA_FORMAT 0

// 1 == set_as_today || 0 == is_same_date
#define TODAY_OR_SAME_DAY 0

struct DATE {
	int year;
	int month;
	int date;
};

struct DATE set_as_today(void);
void printf_date_USA(struct DATE);
void is_same_date(struct DATE, struct DATE);
```
```
[date.cpp]

#include "myheader.h"

// 오늘의 날짜를 구하는 함수
struct DATE set_as_today(void) {
	time_t t = time(NULL);
	struct tm* today = localtime(&t);
	struct DATE ti;
	ti.year = today->tm_year + 1900;
	ti.month = today->tm_mon + 1;
	ti.date = today->tm_mday;
	return ti;
}

// 달을 영문으로 출력하는 함수
void printf_date_USA(struct DATE ti) {
	char month[12][5]{
		"Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sept","Oct","Nov","Dec"
	};
	for (size_t i = 0; i < 12; i++) {
		if (ti.month == i + 1) {
			printf("%s %d %d", month[i], ti.date, ti.year);
		}
	}
}

// 입력받은 날짜와 저장 되어있는 날짜를 비교하는 함수
void is_same_date(struct DATE hld, struct DATE input) {
	// USE_USA_FORMAT == 0 이면 숫자로 년 월 달 출력
#if(USE_USA_FORMAT == 0)
	if ((hld.year == input.year) && (hld.month == input.month) && (hld.date == input.date)) {
		printf("%d/%d/%d은 공휴일 입니다.\n", input.year, input.month, input.date);
	}
	else printf("%d/%d/%d은 공휴일이 아닙니다.\n", input.year, input.month, input.date);
#endif
	// USE_USA_FORMAT == 1 이면 달을 영문으로 출력
# if(USE_USA_FORMAT == 1)
	if ((hld.year == input.year) && (hld.month == input.month) && (hld.date == input.date)) {
		printf_date_USA(input);
		printf("은 공휴일 입니다.\n");
	}
	else {
		printf_date_USA(input);
		printf("은 공휴일이 아닙니다.\n");
	}
#endif
}
```
```
[main.cpp]

#include "myheader.h"

int main(void) {
	struct DATE hld[2] = { 2019,1,1 }; // 공휴일 설정
	struct DATE input;
	struct DATE ti;

	// TODAY_OR_SAME_DAY == 1 일때 오늘 날짜를 출력 USE_USA_FORMAT == 1 이면 달을 영문, 0 일때는 숫자
#if(TODAY_OR_SAME_DAY == 1)
	ti = set_as_today();

#if(USE_USA_FORMAT == 1)
	printf("Today is ");
	printf_date_USA(ti);
#else
	printf("오늘은 %d/%d/%d 입니다.\n", ti.year, ti.month, ti.date);
#endif
#endif

	// TODAY_OR_SAME_DAY == 0 일때 날짜를 입력받아 비교 USE_USA_FORMAT == 1 이면 달을 영문, 0 일때는 숫자
#if(TODAY_OR_SAME_DAY == 0)
	for (;;) {
		printf("날짜(연 월 일)? ");
		scanf("%d %d %d", &input.year, &input.month, &input.date);
		if ((input.year == 0) && (input.month == 0) && (input.date == 0)) {
			break;
		}
		is_same_date(*hld, input);
	}
#endif
}
```
```
[실행 결과]

[USE_USA_FORMAT 0]
[TODAY_OR_SAME_DAY 0]

날짜(연 월 일)? 2019 1 1
2019/1/1은 공휴일 입니다.
날짜(연 월 일)? 2019 1 5
2019/1/5은 공휴일이 아닙니다.
날짜(연 월 일)? 0 0 0
```
```
[실행 결과]

[USE_USA_FORMAT 1]
[TODAY_OR_SAME_DAY 0]

날짜(연 월 일)? 2019 1 1
Jan 1 2019은 공휴일 입니다.
날짜(연 월 일)? 2019 1 7
Jan 7 2019은 공휴일이 아닙니다.
날짜(연 월 일)? 0 0 0
```
```
[실행 결과]

[USE_USA_FORMAT 0]
[TODAY_OR_SAME_DAY 1]

오늘은 2019/10/27 입니다.
```
```
[실행 결과]

[USE_USA_FORMAT 1]
[TODAY_OR_SAME_DAY 1]

Today is Oct 27 2019
```
