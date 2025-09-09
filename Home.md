[연산자]
 1. 산술 연산자

| 연산자 | 설명      | 예시    |
| ------ | --------- | ------- |
| +      | 더하기    | a + b   |
| -      | 빼기      | a - b   |
| *      | 곱하기    | a * b   |
| /      | 나누기    | a / b   |
| %      | 나머지    | a % b   |

```csharp
// 더하기
int sum = 10 + 5;         // 결과: 15
```
```csharp
// 빼기
int difference = 10 - 5;  // 결과: 5
```
```csharp
// 곱하기
int product = 10 * 5;     // 결과: 50
```
```csharp
// 나누기 (정수/정수)
int quotient = 10 / 3;    // 결과: 3
```
```csharp
// 나누기 (실수)
double div = 10 / 3.0;    // 결과: 3.333...
```
```csharp
// 나머지
int remainder = 10 % 3;   // 결과: 1
```


2. 대입 연산자

| 연산자 | 설명            | 예시     |
| ------ | --------------- | -------- |
| =      | 대입            | a = b    |
| +=     | 더하고 대입     | a += b   |
| -=     | 빼고 대입       | a -= b   |
| *=     | 곱하고 대입     | a *= b   |
| /=     | 나누고 대입     | a /= b   |
| %=     | 나머지 대입     | a %= b   |
```csharp
int a = 10;
int b = 5; 
```
일 때
```csharp
// = 대입
b = a;      // b는 10이 됨

// += 더하고 대입
b += 3;     // b = b + 3; 결과는 13

// -= 빼고 대입
b -= 2;     // b = b - 2; 결과는 11

// *= 곱하고 대입
b *= 2;     // b = b * 2; 결과는 22

// /= 나누고 대입
b /= 4;     // b = b / 4; 결과는 5

// %= 나머지 대입
b %= 3;     // b = b % 3; 결과는 2

Console.WriteLine(b); // 출력 결과: 2
```




3. 증감 연산자

| 연산자 | 설명           | 예시   |
| ------ | -------------- | ------ |
| ++     | 1 증가         | a++    |
| --     | 1 감소         | a--    |
```csharp
int a = 3;
int b = 2;

// 후위 증가 연산자: 값 사용 후 1 증가
int result1 = a++ + b;   
// result1 = 3 + 2 = 5, a는 4가 됨

// 전위 증가 연산자: 1 증가 후 값 사용
int result2 = ++b + a;   
// b는 3이 되고, result2 = 3 + 4 = 7

// 후위 감소 연산자: 값 사용 후 1 감소
int result3 = a-- - b;   
// result3 = 4 - 3 = 1, a는 3이 됨

// 전위 감소 연산자: 1 감소 후 값 사용
int result4 = --b - a;   
// b는 2가 되고, result4 = 2 - 3 = -1

Console.WriteLine($"{result1}, {result2}, {result3}, {result4}");
Console.WriteLine($"최종 a: {a}, 최종 b: {b}");

// 출력 결과
// 5, 7, 1, -1
// 최종 a: 3, 최종 b: 2
```



4. 비교(관계) 연산자

| 연산자 | 설명          | 예시    |
| ------ | ------------- | ------- |
| ==     | 같음          | a == b  |
| !=     | 다름          | a != b  |
| <      | 작음          | a < b   |
| >      | 큼            | a > b   |
| <=     | 작거나 같음   | a <= b  |
| >=     | 크거나 같음   | a >= b  |

```csharp
int a = 5;
int b = 10;

Console.WriteLine(a == b);  // 같음: false
Console.WriteLine(a != b);  // 다름: true
Console.WriteLine(a < b);   // 작음: true
Console.WriteLine(a > b);   // 큼: false
Console.WriteLine(a <= b);  // 작거나 같음: true
Console.WriteLine(a >= b);  // 크거나 같음: false
```


5. 논리 연산자

| 연산자 | 설명   | 예시                       |
| ------ | ------ | -------------------------- |
| &&     | AND    | (a > 0) && (b < 5)         |
| \|\|   | OR     | (a > 0) \|\| (b < 5)       |
| !      | NOT    | !(a == b)                  |
```csharp
int a = 3;
int b = 7;

// AND 논리 연산자: 둘 다 참이어야 true
bool andResult = (a > 0) && (b < 5);  // false (b < 5가 거짓)

// OR 논리 연산자: 하나라도 참이면 true
bool orResult = (a > 0) || (b < 5);   // true (a > 0이 참)

// NOT 논리 연산자: 조건 반전
bool notResult = !(a == b);            // true (a != b 이므로)
```


6. 비트 연산자

| 연산자 | 설명        | 예시      |
| ------ | ----------- | --------- |
| &      | AND         | a & b     |
| \|     | OR          | a \| b    |
| ^      | XOR         | a ^ b     |
| ~      | NOT(반전)   | ~a        |
| <<     | 왼쪽 시프트 | a << 2    |
| >>     | 오른쪽 시프트 | a >> 2  |
```
&  두 비트가 모두 1일 때 1로 만듬
|  하나라도 1이면 1로 만듬
^  두 비트가 다르면 1로 만듬
~  모든 비트 반전
<<  비트를 왼쪽으로 이동(곱하기 효과)
>>  비트를 오른쪽으로 이동(나누기 효과)
```
```csharp
int a = 6;   // 2진수 0110
int b = 3;   // 2진수 0011

// 비트 AND
int resultAnd = a & b;   // 2진수: 0010, 결과: 2

// 비트 OR
int resultOr = a | b;    // 2진수: 0111, 결과: 7

// 비트 XOR
int resultXor = a ^ b;   // 2진수: 0101, 결과: 5

// 비트 NOT (반전)
int resultNot = ~a;      // 2진수: 모든 비트 반전, 결과: -7 (2의 보수)

// 왼쪽 시프트 2칸 (곱하기 4)
int resultLeftShift = a << 2;  // 2진수: 110000, 결과: 24

// 오른쪽 시프트 2칸 (나누기 4)
int resultRightShift = a >> 2; // 2진수: 0001, 결과: 1

```

7. 조건 연산자

| 연산자 | 설명            | 예시             |
| ------ | --------------- | ---------------- |
| ? :    | 삼항 연산자     | cond ? a : b     |
| ??     | null 병합 연산자 | a ?? b           |
```csharp
// 삼항 연산자 ? :
int number = 10;
string result = (number % 2 == 0) ? "짝수" : "홀수";
Console.WriteLine(result);  // 출력: 짝수
// 조건식이 true일 때와 false일 때 반환할 값을 한 줄로 표현

// null 병합 연산자 ??
string name = null;
string displayName = name ?? "이름 없음";
Console.WriteLine(displayName);  // 출력: 이름 없음
// 왼쪽 피연산자가 null일 때 오른쪽 값을 반환

```




8. 기타 연산자들

| 연산자    | 설명              | 예시            |
| --------- | ----------------- | --------------- |
| is        | 타입 검사         | a is int        |
| as        | 형변환(실패시 null) | a as string   |
| typeof    | 타입 반환         | typeof(int)     |
| sizeof    | 자료형 크기       | sizeof(int)     |
| new       | 인스턴스 생성     | new Class()     |
| delegate  | 델리게이트 정의   | delegate void D() |
| =>        | 람다 식           | x => x * x      |

