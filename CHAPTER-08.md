## 포인터
* 1번 문제
>> 크기가 3인 double형 배열의 원소의 주소를 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	double arr[3];
	double* p;

	for (int i = 0; i < 3; i++) {
		p = &arr[i];
		// 주소는 %p로 출력
		printf("x[%d]의 주소: %p\n", i, p);
	}
	return 0;
}
```
```
[실행 결과]

x[0]의 주소: 006FFB94
x[1]의 주소: 006FFB9C
x[2]의 주소: 006FFBA4
```
* 2번 문제
>> 포인터를 사용해 배열의 원소를 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	double arr[10] = { 0.1,2,3.4,5.2,4.5,7.8,9.7,1.4,6.6,7.2 };
	double* p;

	for (int i = 0; i < 10; i++) {
		p = &arr[i];
		printf("%6.2f", *p);
	}
	return 0;
}
```
```
[실행 결과]

  0.10  2.00  3.40  5.20  4.50  7.80  9.70  1.40  6.60  7.20
```
* 3번 문제
>> 배열을 포인터를 사용해 순서대로 출력하고 역순으로 한번 더 출력하는 프로그램
```
#include<stdio.h>
int main(void) {
	int arr[10] = { 44,32,65,23,45,76,77,89,23,45 };
	int* p;
	p = &arr[0];

	printf("배열: ");
	for (int i = 0; i < 10; i++) {
		printf("%d ", *p);
		p++;
	}
	printf("\n역순: ");
	for (int i = 0; i < 10; i++) {
		p--;
		printf("%d ", *p);
	}
	return 0;
}
```
```
[실행 결과]

배열: 44 32 65 23 45 76 77 89 23 45
역순: 45 23 89 77 76 45 23 65 32 44
```
* 4번 문제
>> 포인터를 사용해 배열의 평균값을 구하는 프로그램
```
#include<stdio.h>
int main(void) {
	double arr[10] = { 0.1,2,3.4,5.2,4.5,7.8,9.7,1.4,6.6,7.2 };
	double* p;
	double avg = 0;

	printf("배열: ");
	// 배열의 원소를 출력하고 평균값을 avg에 저장
	for (int i = 0; i < 10; i++) {
		printf("%.2f  ", arr[i]);
		p = &arr[i];
		avg = *p + avg;
	}
	printf("\n평균: %f", avg / 10);

	return 0;
}
```
```
[실행 결과]

배열: 0.10  2.00  3.40  5.20  4.50  7.80  9.70  1.40  6.60  7.20
평균: 4.790000
```
* 5번 문제
>> 포인터로 매개변수를 전달해 등차수열을 연산하는 함수 프로그램
```
#include<stdio.h>
void arith_seq(int, int);
int main(void) {
	int arr[10];
	int a, b, * p;

	printf("첫번째 항? ");
	scanf_s("%d", &a);
	printf("공차? ");
	scanf_s("%d", &b);

	// arr[0] = 첫번째 항, 포인터 p = arr[0]
	arr[0] = a;
	p = &arr[0];

	// 포인터 p, 공차 b를 매개변수로 함수에 전달
	arith_seq(*p, b);
	
	return 0;
}
void arith_seq(int p, int num) {
	printf("등차수열: ");

	// 등차수열 연산, 출력
	for (int i = 0; i < 10; i++) {
		printf("%d ", p);
		p = p + num;
	}
}
```
```
[실행 결과]

첫번째 항? 1
공차? 7
등차수열: 1 8 15 22 29 36 43 50 57 64
```
* 6번 문제
>> 배열을 매개변수로 전달받아 배열의 최대값과 최소값을 구하는 함수 프로그램
```
#include<stdio.h>
void get_min_max(int*);
int main(void) {
	int arr[10] = { 23,45,62,12,99,83,23,50,72,37 };

	printf("배열: ");
	// 배열의 원소를 출력
	for (int i = 0; i < 10; i++) {
		printf("%d ", arr[i]);
	}

	// 배열을 매개변수로 함수에 전달
	get_min_max(arr);

	return 0;
}
void get_min_max(int* arr) {
	// 대소비교를 하기 위해 max, min의 초기값은 arr[0]
	int max = arr[0], min = arr[0];

	// 배열의 원소를 대소비교 작으면 min 크면 max에 저장
	for (int i = 0; i < 10; i++) {
		if (min >= arr[i]) {
			min = arr[i];
		}
		if (max <= arr[i]) {
			max = arr[i];
		}
	}

	printf("\n최대값: %d\n", max);
	printf("최소값: %d\n", min);
}
```
```
[실행 결과]

배열: 23 45 62 12 99 83 23 50 72 37
최대값: 99
최소값: 12
```
* 7번 문제
>> 크기가 10인 실수형 배열을 매개변수로 전달해 역순으로 출력하는 함수 프로그램
```
#include<stdio.h>
void reverse_array(double* arr) {
	double* p = &arr[10];

	printf("\n역순: ");

	for (int i = 0; i < 10; i++) {
		p--;
		printf("%.1f  ", *p);
	}
}
int main(void) {
	double arr[10] = { 1.2,3.1,4.3,4.5,6.7,2.3,3.8,7.9,2.3,5.8 };

	printf("배열: ");

	for (int i = 0; i < 10; i++) {
		printf("%.1f  ", arr[i]);
	}

	// 배열을 매개변수로 함수에 전달
	reverse_array(arr);

	return 0;
}
```
```
[실행 결과]

배열: 1.2  3.1  4.3  4.5  6.7  2.3  3.8  7.9  2.3  5.8
역순: 5.8  2.3  7.9  3.8  2.3  6.7  4.5  4.3  3.1  1.2
```
* 8번 문제
>> 크기가 20인 배열을 매개변수로 전달받아 입력받은 정수로 채우는 함수 프로그램
```
#include<stdio.h>
void fill_array(int* parr, int* num) {
	// 포인터 역참조 주소에 값을 저장
	*parr = *num;
}
int main(void) {
	int arr[20];
	int num;

	printf("배열의 원소에 저장할 값? ");
	scanf_s("%d", &num);

	printf("배열: ");

	for (int i = 0; i < 20; i++) {
		fill_array(arr, &num);
		printf("%d ", *arr);
	}

	return 0;
}
```
```
[실행 결과]

배열의 원소에 저장할 값? 7
배열: 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7 7
```
* 9번 문제
>> 4행 5열의 2차원 배열을 매개변수로 전달하고 입력받은 값으로 2차원 배열을 채우는 함수 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include<stdio.h>
void fill_array_2D(int(*arr)[5], int* num) {
	for (int i = 0; i < 4; i++) {
		for (int j = 0; j < 5; j++) {
			arr[i][j] = *num;
			printf("%d ", arr[i][j]);
		}
		printf("\n");
	}
}
int main(void) {
	int arr[4][5];
	int num;

	printf("배열의 원소에 저장할 값? ");
	scanf("%d", &num);

	// 2차원 배열과 num을 매개변수로 전달
	fill_array_2D(arr, &num);

	return 0;
}
```
```
[실행 결과]

배열의 원소에 저장할 값? 3
3 3 3 3 3
3 3 3 3 3
3 3 3 3 3
3 3 3 3 3
```
* 10번 문제
>> 3x3 행렬의 합을 구하는 함수 프로그램
```
#include<stdio.h>
void add_matrix(int(*arr)[3], int(*brr)[3]) {
	printf("X+Y 행렬:\n");
	// 2차원 배열의 합을 구하고 출력
	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%4d", arr[i][j] + brr[i][j]);
		}
		printf("\n");
	}
}
int main(void) {
	int arr[3][3] = { {10,20,30},{40,50,60},{70,80,90} };
	int brr[3][3] = { {9,8,7},{6,5,4},{3,2,1} };

	printf("X 행렬:\n");
	// X 2차원 배열 출력
	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%3d ", arr[i][j]);
		}
		printf("\n");
	}

	printf("Y 행렬:\n");
	// Y 2차원 배열 출력
	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%3d ", brr[i][j]);
		}
		printf("\n");
	}

	// X,Y 2차원 배열을 매개변수로 전달
	add_matrix(arr, brr);

	return 0;
}
```
```
[실행 결과]

X 행렬:
 10  20  30
 40  50  60
 70  80  90
Y 행렬:
  9   8   7
  6   5   4
  3   2   1
X+Y 행렬:
  19  28  37
  46  55  64
  73  82  91
```
* 11번 문제
>> 포인터를 사용해 입력받은 가로, 세로의 길이를 함수로 전달해 직사각형의 넓이와 둘레를 출력하는 프로그램
```
#include<stdio.h>
void get_rect_info(int* pa, int* pb) {
	int area, girth;

	// 넓이, 둘레 계산
	area = (*pa) * (*pb);
	girth = (*pa + *pb) * 2;

	printf("넓이: %d, 둘레: %d", area, girth);
}
int main(void) {
	int a, b;

	printf("가로? ");
	scanf_s("%d", &a);
	printf("세로? ");
	scanf_s("%d", &b);

	int* pa = &a;
	int* pb = &b;

	// 포인터 pa,pb를 매개변수로 전달
	get_rect_info(pa, pb);

	return 0;
}
```
```
[실행 결과]

가로? 10
세로? 20
넓이: 200, 둘레: 60
```
* 12번 문제
>> 정수형 배열과 키 값을 매개변수로 전달받아 키 값을 모두 찾아 배열에 저장해 리턴하는 함수 프로그램
```
#include<stdio.h>
int find_all_in_array(int* arr, int size, int key) {
	int count = 0; 

	// key값과 동일한 배열원소 발견시 index를 arr에 저장 후 count++
	for (int i = 0; i < size; i++) {
		if (arr[i] == key) {
			arr[count] = i;
			count++;
		}
	}
	return count;	
}
int main(void) {
	int arr[10] = { 12,45,62,12,99,83,23,12,72,37 };
	int key, index;
	int size = 10; // 배열의 크기

	for (int i = 0; i < 10; i++) {
		printf("%3.d", arr[i]);
	}

	printf("\n찾을 값? ");
	scanf_s("%d", &key);

	// 배열, 배열의 크기, key값을 매개변수로 전달
	index = find_all_in_array(arr, size, key);

	printf("찾은 항목은 모두 %d개입니다.\n", index);
	printf("찾은 항목의 인덱스: ");

	// 항목의 인덱스 출력
	for (int i = 0; i < index; i++) {
		printf("%3d", arr[i]);
	}

	return 0;
}
```
```
[실행 결과]

 12 45 62 12 99 83 23 12 72 37
찾을 값? 12
찾은 항목은 모두 3개입니다.
찾은 항목의 인덱스:   0  3  7
```
* 13번 문제
>> 크기가 10인 2개의 정수형 배열을  매개변수로 전달받아 두 배열의 원소들의 값을 맞바꾸는 함수 프로그램
```
#include<stdio.h>
void swap_array(int* arr, int* brr) {
	int temp[10];

	// temp에 임시로 arr를 저장
	for (int i = 0; i < 10; i++) {
		temp[i] = arr[i];
	}

	// a배열에 b배열을 저장하고, temp에 저장된 a배열을 b배열로 저장
	for (int i = 0; i < 10; i++) {
		arr[i] = brr[i];
		brr[i] = temp[i];
	}
}
int main(void) {
	int arr[10] = { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
	int brr[10] = { 9, 8, 7, 6, 5, 4, 3, 2, 1, 0 };

	printf("a:");
	// a배열의 원소 출력
	for (int i = 0; i < 10; i++) {
		printf("%3d", arr[i]);
	}

	printf("\nb:");
	// b배열의 원소 출력
	for (int i = 0; i < 10; i++) {
		printf("%3d", brr[i]);
	}

	printf("\n<< swap_array 호출 후 >>\n");

	// a,b 배열을 매개변수로 전달
	swap_array(arr, brr);

	printf("a:");
	// a배열의 원소 출력
	for (int i = 0; i < 10; i++) {
		printf("%3d", arr[i]);
	}

	printf("\nb:");
	// b배열의 원소 출력
	for (int i = 0; i < 10; i++) {
		printf("%3d", brr[i]);
	}

	return 0;
}
```
```
[실행 결과]

a:  0  1  2  3  4  5  6  7  8  9
b:  9  8  7  6  5  4  3  2  1  0
<< swap_array 호출 후 >>
a:  9  8  7  6  5  4  3  2  1  0
b:  0  1  2  3  4  5  6  7  8  9
```
* 14번 문제
```
#include<stdio.h>
#include<stdlib.h>
#include<time.h>
void rand_array(int *arr) {
	for (int i = 0; i < 10; i++) {
		arr[i] = rand() % 100;
	}
}
int main(void) {
	srand(time(NULL));
	int arr[10];
	int count = rand() % 10;
	
	printf("count = %d\n", count);
	for (int i = 0; i < count; i++) {
		rand_array(arr);
		for (int j = 0; j < 10; j++) {
			printf("%4d", arr[j]);
		}
		printf("\n");
	}
}
```
```
[실행 결과]


```
* 15번 문제
```
#include<stdio.h>
#include<stdlib.h>
#include<time.h>
void sort_array(int *arr) {
	int temp
	for (int i = 0; i < 10; i++) {
		for (int j = 0; j < 9; j++) {
			if (arr[j] > arr[j + 1]) {
				temp= arr[j];
				arr[j] = arr[j + 1];
				arr[j + 1] = temp
			}
		}
	}
	printf("\n정렬 후:");
	for (int i = 0; i < 10; i++) {
		printf("%3d", arr[i]);
	}
}
int main(void) {
	srand(time(NULL));
	int arr[10];

	printf("정렬 전:");
	for (int i = 0; i < 10; i++) {
		arr[i] = rand() % 100;
		printf("%3d", arr[i]);
	}
	sort_array(arr);
}
```
```
[실행 결과]


```
* 16번 문제
```
#include<stdio.h>
#include<stdlib.h>
#include<time.h>
void Ascending(int *arr) {
	int temp;
	for (int i = 0; i < 10; i++) {
		for (int j = 0; j < 9; j++) {
			if (arr[j] > arr[j + 1]) {
				temp = arr[j];
				arr[j] = arr[j + 1];
				arr[j + 1] = temp;
			}
		}
	}
	printf("\n오름차순 정렬 후:");
	for (int i = 0; i < 10; i++) {
		printf("%3d", arr[i]);
	}
}
void Descending(int* arr) {
	int min;
	for (int i = 0; i < 10; i++) {
		for (int j = 0; j < 9; j++) {
			if (arr[j] < arr[j + 1]) {
				min = arr[j];
				arr[j] = arr[j + 1];
				arr[j + 1] = min;
			}
		}
	}
	printf("\n내림차순 정렬 후:");
	for (int i = 0; i < 10; i++) {
		printf("%3d", arr[i]);
	}
}
int main(void) {
	srand(time(NULL));
	int arr[10];

	printf("정렬 전:");
	for (int i = 0; i < 10; i++) {
		arr[i] = rand() % 100;
		printf("%3d", arr[i]);
	}
	Ascending(arr);
	Descending(arr);
}
```
```
[실행 결과]


```
* 17번 문제
```
#include<stdio.h>
void add_to_multiset(int* arr, int i, int a) {
	for (int j = 0; j <= i; j++) {
		printf("%d ", arr[j]);
	}
}
int main(void) {
	int arr[10];
	int a;

	for (int i = 0; i < 10; i++) {
		printf("배열에 추가할 원소? ");
		scanf_s("%d", &a);
		arr[i] = a;
		add_to_multiset(arr,i, a);
		printf("\n");
	}
}

```
```
[실행 결과]


```
* 18번 문제
```
#include<stdio.h>
void add_to_set(int* arr, int i, int a) {
	for (int j = 0; j <= i; j++) {
		printf("%d ", arr[j]);
	}
}
int main(void) {
	int arr[10];
	int a;

	for (int i = 0; i < 10; i++) {
		printf("배열에 추가할 원소? ");
		scanf_s("%d", &a);
		arr[i] = a;
		for (int n = 0; n < i; n++) {
			if (arr[n] == arr[i]) {
				printf("\n해당 원소가 이미 [%d]에 존재합니다.\n", n);
				i--;
			}
		}
		add_to_set(arr,i, a);
		printf("\n");
	}
}

```
```
[실행 결과]


```