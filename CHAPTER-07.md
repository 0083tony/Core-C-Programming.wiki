## 배열
* 1번 문제
```
#include<stdio.h>
int main(void) {
	int a, b;
	int arr[9];
	
	printf("첫 번째 항? ");
	scanf_s("%d", &a);
	printf("공차? ");
	scanf_s("%d", &b);

	arr[0] = a;
	arr[1] = arr[0] + b;
	arr[2] = arr[1] + b;
	arr[3] = arr[2] + b;
	arr[4] = arr[3] + b;
	arr[5] = arr[4] + b;
	arr[6] = arr[5] + b;
	arr[7] = arr[6] + b;
	arr[8] = arr[7] + b;
	arr[9] = arr[8] + b;

	printf("등차수열:");

	for (int i = 0; i < 10; i++) {
		printf(" %d", arr[i]);
	}
}

```
```
[실행 결과]


```
* 2번 문제
```
#include<stdio.h>
int main(void) {
	float a, b;
	float arr[9];
	
	printf("첫 번째 항? ");
	scanf_s("%f", &a);
	printf("공차? ");
	scanf_s("%f", &b);

	arr[0] = a;
	arr[1] = arr[0] * b;
	arr[2] = arr[1] * b;
	arr[3] = arr[2] * b;
	arr[4] = arr[3] * b;
	arr[5] = arr[4] * b;
	arr[6] = arr[5] * b;
	arr[7] = arr[6] * b;
	arr[8] = arr[7] * b;
	arr[9] = arr[8] * b;

	printf("등차수열: %.1f", arr[0]);

	for (int i = 1; i < 10; i++) {
		printf(" %.0f", arr[i]);
	}
}
```
```
[실행 결과]


```
* 3번 문제
```
#include<stdio.h>
int main(void) {
	int arr[10]{ 23,45,62,12,99,83,23,50,72,37 };
	int i, max, min;

	max = arr[0];
	min = arr[0];

	printf("배열: ");
	for (i = 0; i < 10; i++) {
		printf("%d ", arr[i]);
	}
	for (i = 0; i < 10; i++) {
		if (arr[i] > max) {
			max = arr[i];
		}
		if (arr[i] < min) {
			min = arr[i];
		}
	}
	printf("\n최대값: %d\n", max);
	printf("최소값: %d\n", min);
}
```
```
[실행 결과]


```
* 4번 문제
```
#include<stdio.h>
int main(void) {
	int arr[10]{ 23,45,62,12,99,83,23,50,72,37 };
	int i, max, min;
	int max_index, min_index;

	max = arr[0];
	min = arr[0];

	printf("배열: ");
	for (i = 0; i < 10; i++) {
		printf("%d ", arr[i]);
	}
	for (i = 0; i < 10; i++) {
		if (arr[i] > max) {
			max = arr[i];
			max_index = i;
		}
		if (arr[i] < min) {
			min = arr[i];
			min_index = i;
		}
	}
	printf("\n최대값: 인덱스= %d 값= %d\n", max_index, max);
	printf("최소값: 인덱스= %d 값= %d\n", min_index, min);
}
```
```
[실행 결과]


```
* 5번 문제
```
#include<stdio.h>
int main(void) {
	int arr[10]{ 23,45,62,12,99,83,23,50,12,37 };
	int i, j, n, m;
	
	printf("배열: ");

	for (i = 0; i < 10; i++) {
		printf("%d ", arr[i]);
	}
	printf("\n찾을 값? ");
	scanf_s("%d", &n);

	for (j = 10; j >= 0; --j) {
		if (arr[j] == n) {
			m = j + 1;
			printf("%d 는 %d번째 원소입니다.", n, m);
			return 0;
		}		
	}	
}
```
```
[실행 결과]


```
* 6번 문제
```
#include<stdio.h>
int main(void) {
	int i, j;
	float arr[10]{ 1.2,3.4,2.5,6.6,7.7,7.8,6.8,9.7,4.0,1.1 };

	printf("배열: ");
	for (i = 0; i < 10; i++) {
		printf("%.1f  ", arr[i]);
	}
	printf("\n역순: ");
	for (j = 9; j >= 0; j--) {
		printf("%.1f  ", arr[j]);
	}
}
```
```
[실행 결과]


```
* 7번 문제
```
#include<stdio.h>
int fill_array(int a) {
	int i;
	int arr[20];

	for (i = 0; i < 20; i++) {
		arr[i] = a;
		printf("%d  ", arr[i]);
	}
	return 0;
}
int main(void) {
	int a;
	
	printf("배열의 원소에 저장할 값? ");
	scanf_s("%d", &a);
	fill_array(a);
}

```
```
[실행 결과]


```
* 8번 문제
```
#include<stdio.h>
int main(void) {
	int arr[5];
	float price, n;

	printf("상품가 5개를 입력하세요:\n");

	for (int i = 0; i < 5; i++) {
		scanf_s("%d", &arr[i]);
	}

	printf("할인율(%%)? ");
	scanf_s("%f", &n);

	for (int i = 0; i < 5; i++) {
		price = arr[i] - (arr[i] * (0.01 * n));
		printf("가격:%8d --> 할인가:%8.0f\n", arr[i], price);
	}
}
```
```
[실행 결과]


```
* 9번 문제
```
#include<stdio.h>
int main(void) {
	int arr[11];
	int a;

	printf("1 ~ 12월 까지 핸드폰 요금을 입력하세요.\n");
	
	for (int j = 0; j < 12; j++) {
		scanf_s("%d", &arr[j]);
	}

	for (int i = 0; i < 12; i++) {
		printf("\n%d월 %d: ", i + 1, arr[i]);
		a = arr[i] / 2000;
		
		for (int l = 0; l < a; l++) {
			printf("*");
		}
	}
}
```
```
[실행 결과]


```
* 10번 문제
```
#include<stdio.h>
int main(void) {
	int arr[3][3] = { {10,20,30},{40,50,60},{70,80,90} };
	int brr[3][3] = { {9,8,7},{6,5,4},{3,2,1} };

	printf("X 행렬:\n");
	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%3d ", arr[i][j]);
		}
		printf("\n");
	}
	printf("Y 행렬:\n");
	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%3d ", brr[i][j]);
		}
		printf("\n");
	}
	printf("\nX+Y 행렬:\n");

	for (int i = 0; i < 3; i++) {
		for (int j = 0; j < 3; j++) {
			printf("%3d", arr[i][j] + brr[i][j]);
		}
		printf("\n");
	}
}
```
```
[실행 결과]


```
* 11번 문제
```
#include<stdio.h>
int main(void) {
	float arr[5][4], avg[3];
	float avg1;

	for (int i = 0; i < 5; i++) {
		printf("학생   %d번:", i + 1);
		for (int j = 0; j < 4; j++) {
			scanf_s("%f", &arr[i][j]);
			if ((j < 3) && (arr[i][j] > 30) || (j == 3) && (arr[i][j] > 10)) {
				printf("성적을 잘못 입력하였습니다.");
				return 0;
			}
		}
	}
	for (int c = 0; c < 4; c++) {
		avg[c] = (arr[0][c] + arr[1][c] + arr[2][c] + arr[3][c] + arr[4][c]) / 5;
	}
	printf("\n");
	for (int a = 0; a < 5; a++) {
		printf("학생   %d번: ", a + 1);
		avg1 = 0;
		for (int b = 0; b < 4; b++) {
			printf("%10.0f", arr[a][b]);
			avg1 = arr[a][b] + avg1;
			if (b == 3) {
				printf(" ==> %.0f\n", avg1);
			}
		}
		if (a == 4) {
			printf("\n항목별 평균: %10.2f%10.2f%10.2f%10.2f", avg[0], avg[1], avg[2], avg[3]);
		}
	}
}
```
```
[실행 결과]


```
* 12번 문제
```
#include<stdio.h>
int main(void) {
	int arr[10] = { 1,2,3,4,5,6,7,8,9,10 };
	int a = 0, add = 0, n = 0;
	
	for (;;) {
		for (int i = 0; i < 9; i++) {
			printf("현재 좌석: ");
			if (add != 0) {
				for (int j = 0; j < add; j++) {
					printf("X ");
				}
			}
			for (int k = 0; k < (10 - add); k++) {
				printf("O ");
			}
			printf("\n예매할 좌석수? ");
			scanf_s("%d", &a);
			add = a + add;
			for (int l = 0; l < a; l++) {
				n++;
				printf("%d ", arr[n-1]);
			}
			printf("번 좌석을 예매했습니다.\n");
			if (add == 10)
				return 0;
		}
	}
}
```
```
[실행 결과]


```
* 13번 문제
```
#include<stdio.h>
#include<stdlib.h>
#include<time.h>
int main(void) {
	unsigned char arr[16], brr[16];
	srand(time(NULL));

	for (int i = 0; i < 16; i++) {
		arr[i] = rand() % 256;
		brr[i] = rand() % 256;
	}
	printf("image1: ");
	for (int i = 0; i < 16; i++) {
		printf("%4X", arr[i]);
	}
	printf("\nimage2: ");
	for (int i = 0; i < 16; i++) {
		printf("%4X", brr[i]);
	}
	printf("\nimage3: ");
	for (int i = 0; i < 16; i++) {
		printf("%4X", arr[i] | brr[i]);
	}
}
```
```
[실행 결과]


```
* 14번 문제
```
#include<stdio.h>
#include<stdlib.h>
#include <time.h> 
void suf(int* arr) {
	srand(time(NULL));
	size_t i; // 오버플로우 오류로 int가 아닌 size_t 사용
	for (i = 0; i < 10; i++) {
		size_t j = i + rand() / (RAND_MAX / (10 - i) + 1);
		int t = arr[j];
		arr[j] = arr[i];
		arr[i] = t;
		printf("%4d", t);
	}
}
int main(void) {
	int arr[10] = { 12,64,80,42,67,9,8,7,56,48 };

	printf("셔플 전: ");
	for (int i = 0; i < 10; i++) {
		printf("%4d", arr[i]);
	}
	printf("\n셔플 후: ");
	suf(arr);
}
```
```
[실행 결과]


```
* 15번 문제
```
#include<stdio.h>
void zero_array(int arr) {
	for (int i = 0; i < 10; i++) {
		arr = 0;
		printf("%3d", arr);
	}
}
int main(void) {
	int arr[10] = { 0,1,2,3,4,5,6,7,8,9 };

	zero_array(*arr);
}
```
```
[실행 결과]


```
* 16번 문제
```
#include<stdio.h>
void find_array(int *arr, int a) {
	for (int i = 0; i < 10; i++) {
		if (arr[i] == a) {
			printf("%d는 %d번째 원소입니다.\n", a, i+1);
		}
		else
			printf("올바른 숫자를 입력하세요.\n");
		break;
	}
}
int main(void) {
	int arr[10] = { 23,45,62,12,99,83,23,50,72,37 };
	int a;

	for (int i = 0; i < 10; i++) {
		printf("%4d", arr[i]);
	}
	printf("\n찾을 값? ");
	scanf_s("%d", &a);
	find_array(arr, a);
}
```
```
[실행 결과]


```
* 17번 문제
```
#include<stdio.h>
int main(void) {
	int arr[10];

	for (int i = 0; i < 10; i++) {
		printf("배열에 추가할 원소? ");
		scanf_s("%d", &arr[i]);
		for (int j = 0; j <= i; j++) {
			printf("%4d", arr[j]);
		}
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
int main(void) {
	int arr[10];
	int overlap = 0;

	for (int i = 0; i < 10; i++) {
		printf("배열에 추가할 원소? ");
		scanf_s("%d", &arr[i]);
		for (int n = 0; n < i; n++) {
			if (arr[n] == arr[i]) {
				printf("\n해당 원소가 이미 [%d]에 존재합니다.\n", n);
				i--;
			}
		}
		for (int j = 0; j <= i; j++) {
			printf("%4d", arr[j]);
		}
		printf("\n");
	}
}
```
```
[실행 결과]


```