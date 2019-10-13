## 변수, 함수의 활용 및 동적 메모리
* 1번 문제
>> 재귀 함수를 사용해 정수의 자릿수를 구하는 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int count_digits(int a) {
	if (a == 0)
		return 0;
	else
		return count_digits(a / 10) + 1;
}
int main(void) {
	int a;
	for (;;) {
		printf("정수? ");
		scanf("%d", &a);
		if (a == 0)
			break;
		printf("count of dihits: %d\n", count_digits(a));
		getchar();
	}
}
```
* 2번 문제
>> 재귀 함수를 사용해 정수에 있는 모든 수의 합을 구하는 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int sum_digits(int num, int a) {
	if (num == 0)
		return 0;
	else
		return num % a + sum_digits((num - num % a) / 10, a);
}
int main(void) {
	int n, a = 10;
	for (;;) {
		printf("정수? ");
		scanf_s("%d", &n);
		if (n == 0)
			break;
		printf("sum of digits: %d\n", sum_digits(n, a));
		getchar();
	}
}
```
* 3번 문제
>> 재귀 함수를 사용해 피보나치 수열의 n번 항까지를 출력하는 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int fibonacci(int num) {
	if (num == 0)
		return 0;
	else if (num == 1)
		return 1;
	else return fibonacci(num - 1) + fibonacci(num - 2);
}
int main(void) {
	int n;

	printf("피보나치 수를 입력하세요 ");
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) {
		printf("%d ", fibonacci(i));
	}
}
```
* 4번 문제
>> 3번 문제의 피보나치 프로그램을 'Dynamic Programming'을 사용해 개선시킨 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
long long fibo[1000] = { 0,1,1, };
long long fibonacci(int num) {
	if (num == 1 || num == 2)
		return 1;
	else if (fibo[num])
		return fibo[num];
	else
		return fibo[num] = fibonacci(num - 1) + fibonacci(num - 2);
}
int main(void) {
	int n;

	printf("피보나치 수를 입력하세요 ");
	scanf("%d", &n);
	for (int i = 1; i <= n; i++) {
		printf("%lld ", fibonacci(i));
	}
}
```
* 5번 문제
>> 재귀 함수를 사용하여 N의 거듭제곱을 구하는 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int power(int num,int i) {
	if (i == 0)
		return 1;
	else
		return num * power(num, i - 1);
}
int main(void) {
	int num;
	printf("밑(base)? ");
	scanf("%d", &num);
	for (int i = 0; i < 10; i++) {
		printf("%d ^ %d = %d\n", num, i, power(num, i));
	}
}
```
* 6번 문제
>> 5번 문제의 거듭제곱 프로그램을 'Dynamic Programming'을 사용해 개선시킨 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int arr[10][10];
int power(int num,int i) {
	if (i == 0)
		return 1;
	else
		return arr[num][i] = num * power(num, i - 1);
}
int main(void) {
	int num;
	printf("밑(base)? ");
	scanf("%d", &num);
	for (int i = 0; i < 10; i++) {
		printf("%d ^ %d = %d\n", num, i, power(num, i));
	}
}
```
* 7번 문제
>> 재귀 함수를 사용해 피보나치 수열과 거듭제곱을 구하는 함수의 함수포인터를 사용한 프로그램
```
#define _CRT_SECURE_NO_WARNINGS
#include <stdio.h>
int fibonacci(int num) {
	if (num == 0)
		return 0;
	else if (num == 1)
		return 1;
	else return fibonacci(num - 1) + fibonacci(num - 2);
}
int power(int num, int i) {
	if (i == 0)
		return 1;
	else
		return num * power(num, i - 1);
}
int main(void) {
	int (*fibo)(int);
	int (*po)(int, int);
	int num;
	int result;
	fibo = fibonacci;
	po = power;
	printf("밑(base)? ");
	scanf("%d", &num);
	for (int i = 0; i < 10; i++) {
		result = po(num, i);
		printf("%d ^ %d = %d\n", num, i, result);
	}
	printf("\n\n");
	printf("피보나치 수를 입력하세요 ");
	scanf("%d", &num);
	for (int i = 1; i <= num; i++) {
		result = fibo(i);
		printf("%d ", result);
	}
}
```