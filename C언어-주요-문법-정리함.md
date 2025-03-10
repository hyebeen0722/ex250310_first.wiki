C 언어의 주요 문법을 정리해 보겠습니다. C 언어는 절차적 언어로, 다양한 프로그래밍 작업을 수행하는 데 필요한 기본적인 문법을 제공합니다.

### 1. **주석 (Comments)**
주석은 코드의 설명을 추가하는 데 사용됩니다. C 언어에서는 두 가지 형태의 주석을 사용합니다.

```c
// 한 줄 주석

/*
   여러 줄 주석
   여기서 주석은 여러 줄로 작성 가능
*/
```

### 2. **변수 선언 (Variable Declaration)**
변수는 데이터를 저장하는 메모리 공간을 의미합니다. C 언어에서는 변수 선언 시 타입을 지정해야 합니다.

```c
int x;  // 정수형 변수 x 선언
float y; // 실수형 변수 y 선언
char c;  // 문자형 변수 c 선언
```

### 3. **데이터 타입 (Data Types)**
C 언어에서 사용되는 주요 데이터 타입은 다음과 같습니다.

- `int` : 정수형
- `float` : 부동소수점 숫자형
- `double` : 더 높은 정밀도의 부동소수점 숫자형
- `char` : 문자형
- `void` : 반환 값이 없는 함수에서 사용

### 4. **연산자 (Operators)**

#### 산술 연산자 (Arithmetic Operators)
```c
+  : 덧셈
-  : 뺄셈
*  : 곱셈
/  : 나눗셈
%  : 나머지
```

#### 비교 연산자 (Comparison Operators)
```c
==  : 같음
!=  : 같지 않음
<   : 작음
>   : 큼
<=  : 작거나 같음
>=  : 크거나 같음
```

#### 논리 연산자 (Logical Operators)
```c
&&  : 논리 AND
||  : 논리 OR
!   : 논리 NOT
```

#### 대입 연산자 (Assignment Operators)
```c
=   : 대입
+=  : 더한 후 대입
-=  : 뺀 후 대입
*=  : 곱한 후 대입
/=  : 나눈 후 대입
%=  : 나머지 후 대입
```

### 5. **조건문 (Conditional Statements)**
조건문은 주어진 조건에 따라 코드 실행 흐름을 제어하는 문법입니다.

#### `if` 문
```c
if (조건) {
    // 조건이 참일 때 실행되는 코드
}
```

#### `if-else` 문
```c
if (조건) {
    // 조건이 참일 때 실행되는 코드
} else {
    // 조건이 거짓일 때 실행되는 코드
}
```

#### `switch` 문
```c
switch (변수) {
    case 값1:
        // 값1일 때 실행
        break;
    case 값2:
        // 값2일 때 실행
        break;
    default:
        // 모든 값에 해당하지 않을 때 실행
}
```

### 6. **반복문 (Loops)**

#### `for` 문
```c
for (초기화; 조건; 증가/감소) {
    // 조건이 참일 때 실행되는 코드
}
```

#### `while` 문
```c
while (조건) {
    // 조건이 참일 때 실행되는 코드
}
```

#### `do-while` 문
```c
do {
    // 조건에 상관없이 한 번 실행
} while (조건);
```

### 7. **배열 (Arrays)**
배열은 같은 데이터 타입의 여러 값을 저장할 수 있는 자료형입니다.

```c
int arr[5];  // 5개의 정수를 저장할 수 있는 배열 선언
arr[0] = 10; // 첫 번째 요소에 값 할당
```

### 8. **함수 (Functions)**
함수는 특정 작업을 수행하는 코드 블록입니다. 함수는 호출하여 사용할 수 있습니다.

```c
// 함수 선언
return_type 함수명(매개변수들) {
    // 함수 본문
    return 값; // 반환값 (필요한 경우)
}

// 함수 호출
함수명(매개변수);
```

#### 예시: 간단한 함수
```c
#include <stdio.h>

int add(int a, int b) {
    return a + b;
}

int main() {
    int result = add(3, 4);
    printf("결과: %d\n", result);  // 결과: 7
    return 0;
}
```

### 9. **포인터 (Pointers)**
포인터는 변수의 주소를 저장하는 변수입니다.

```c
int a = 10;
int *p = &a;  // a의 주소를 p에 저장
printf("%d", *p);  // 포인터 p가 가리키는 값 (a의 값)을 출력
```

### 10. **구조체 (Structures)**
구조체는 서로 다른 데이터 타입을 하나의 변수로 묶을 수 있는 자료형입니다.

```c
struct Person {
    char name[50];
    int age;
};

struct Person p1;
p1.age = 30;
strcpy(p1.name, "John");
```

### 11. **입출력 함수 (Input/Output)**
C 언어에서 입출력 함수는 `stdio.h` 라이브러리를 통해 제공됩니다.

- `printf()` : 화면에 출력
- `scanf()` : 사용자 입력 받기

```c
#include <stdio.h>

int main() {
    int x;
    printf("정수를 입력하세요: ");
    scanf("%d", &x);  // 사용자로부터 정수 입력 받기
    printf("입력한 정수: %d\n", x);
    return 0;
}
```

### 12. **파일 입출력 (File I/O)**
파일을 열고, 읽고, 쓰는 기능을 제공합니다.

```c
#include <stdio.h>

int main() {
    FILE *fp = fopen("example.txt", "w");  // 파일 열기
    if (fp == NULL) {
        printf("파일 열기 실패\n");
        return 1;
    }
    fprintf(fp, "Hello, C language!");  // 파일에 문자열 쓰기
    fclose(fp);  // 파일 닫기
    return 0;
}
```

### 결론
C 언어는 구조가 간단하고, 효율적인 시스템 프로그래밍을 할 수 있는 강력한 언어입니다. 위의 문법은 C 언어를 배우는 데 있어서 기초적인 요소들입니다. 각 문법을 연습하고 이해하는 것이 중요합니다.