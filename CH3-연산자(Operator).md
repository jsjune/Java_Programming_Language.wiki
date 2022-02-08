# 1. 연산자(operator)
### 1. 연산자와 피연산자
- 연산자(operator) : 연산을 수행하는 기호(+,-,*,/ 등)
- 피연산자(operand) : 연산자의 작업 대상(변수, 상수, 리터럴, 수식)
<br>

### 2. 식과 대입연산자
<br>

### 3. 연산자의 종류
<br>

### 4. 연산자의 우선순위와 결합규칙
<br>

### 5. 산술 변환(usual arithmetic conversion)
- 산술 변환 : 연산 수행 직전에 발생하는 피연산자의 자동 형변환
   - 두 피연산자의 타입을 같게 일치시킨다.(보다 큰 타입으로 일치)
   - 피연산자의 타입이 int보다 작은 타입이면 int로 변환된다

<br><br>
---
<br><br><br>
# 2. 단항 연산자
### 1. 증감 연산자 ++,--
- j = ++i; // 전위형 -> ++i; // 증가후에 -> j=i; // 참조하여 대입
- j = i++; // 후위형 -> j=i; // 참조하여 대입 후에 -> i++; //증가

타입|설명|사용예
---|---|---
전위형|값이 참조되기 전에 증가시킨다.|j = ++i;
후위형|값이 참조된 후에 증가시킨다.|j = i++;

```
		int i = 5, j = 0;

		j = i++; // 후위형, 참조하여 대입 후에 -> 증가
		System.out.println("j=i++; 실행 후, i=" + i + ", j=" + j);

		i = 5;
		j = 0;

		j = ++i; // 전위형, 증가 후에 -> 참조하여 대입
		System.out.println("j=++i; 실행 후, i=" + i + ", j=" + j);

> j=i++; 실행 후, i=6, j=5
> j=++i; 실행 후, i=6, j=6
```
<br>

### 2. 부호 현산자 +,-

<br><br>
---
<br><br><br>
# 3. 산술 연산자
### 1. 사칙 연산자 +,-,*,/
```
		int a = 1_000_000;
		int b = 2_000_000;
		long c1 = a * b;
		long c2 = (long) a * b;

		System.out.println(c1);
		System.out.println(c2);

> -1454759936
> 2000000000000
```
```
		long a = 1_000_000*1_000_000;
		long b = 1_000_000*1_000_000L;
		
		System.out.println("a="+a);
		System.out.println("b="+b);

> a=-727379968
> b=1000000000000 
```
- int 1000000 * int 1000000 -> int -727379968 오버플로우 발생!!
- int 1000000 * long 1000000L -> long 1000000L * long 1000000L -> long 1000000000000L
<br>

```
		int a = 1000000;
		
		int result1 = a*a/a;
		int result2 = a/a*a;
		
		System.out.printf("%d * %d / %d = %d\n",a,a,a,result1);
		System.out.printf("%d / %d * %d = %d\n",a,a,a,result2);

> 1000000 * 1000000 / 1000000 = -727
> 1000000 / 1000000 * 1000000 = 1000000
```
- 1000000 * 1000000 / 1000000<br>-> -727379968 / 1000000 오버플로우 발생!!<br>-> -727
- 1000000 / 1000000 * 1000000<br>-> 1 * 1000000<br>-> 1000000
<br>

- 유니코드

문자|코드|문자|코드|문자|코드
---|---|---|---|---|---
0|48|A|65|a|97
1|49|B|66|b|98
2|50|C|67|c|99
3|51|D|68|d|100
...|...|...|...|...|...
9|57|Z|90|z|122

```
		char c = 'a';
		for (int i = 0; i < 26; i++) {
			System.out.print(c++); // 'a'부터 26개의 문자를 출력
		}
		System.out.println("");
		
		c = 'A';
		for (int i = 0; i < 26; i++) {
			System.out.print(c++); // 'A'부터 26개의 문자를 출력
		}
		System.out.println("");

		c = '0';
		for (int i = 0; i < 10; i++) {
			System.out.print(c++); // '0'부터 10개의 문자를 출력
		}

> abcdefghijklmnopqrstuvwxyz
> ABCDEFGHIJKLMNOPQRSTUVWXYZ
> 0123456789
```
```
		char lowerCase = 'a';
		char upperCase = (char)(lowerCase - 32);
		System.out.println(upperCase);

> A
```
<br>

```
		float pi = 3.141592f;
		float shortpi = (int)(pi * 1000) / 1000f;
		System.out.println(shortpi);

> 3.141
(int)(pi * 1000) / 1000f;
(int)(3141.592f) / 1000f;
3141 / 1000f
3141.0f / 1000f -> 3.141f

		double pi = 3.141592;
		double shortPi = (int)(pi * 1000 + 0.5) / 1000.0;
		System.out.println(shortPi);

> 3.142
(int)(pi * 1000 + 0.5) / 1000.0;
(int)(3141.592 + 0.5) / 1000.0;
3142 / 1000.0
3142.0 / 1000.0 -> 3.142

		double pi = 3.141592;
		double shortPi = Math.round(pi * 1000) / 1000.0; // 반올림 메소드
		System.out.println(shortPi);

> 3.142
```
<br>

### 2. 나머지 연산자 %

<br><br>
---
<br><br><br>
# 4. 비교 연산자
### 1. 대소비교 연산자 <,>,<=,>=
<br>

### 2. 등가비교 연산자 ==,!=

<br><br>
---
<br><br><br>
# 5. 논리 연산자
### 1. 논리 연산자 &&,||,!
<br>

### 2. 비트 연산자 &,|,^,~,<<,>>

<br><br>
---
<br><br><br>
# 6. 그 외의 연산자
### 1. 조건 연산자 ?:
<br>

### 2. 대입 연산자 =,op=