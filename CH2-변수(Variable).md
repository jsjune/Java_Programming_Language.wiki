# 1. 변수와 상수
### 1. 변수 
   - 단 하나의 값을 저장할 수 있는 메모리 공간
<br>

### 2. 변수의 선언과 초기화
   - `int age;` // int 타입으로 age라는 이름의 변수를 선언
   - 변수를 선언하면 메모리의 빈 공간에 **변수타입**에 알맞은 크기의 저장공간이 확보되고, 앞으로 이 저장공간은 **변수이름**을 통해 사용 가능
   - `int age = 25;` // 변수를 age로 선언하고 25로 초기화 한다.
   - 변수의 초기화란, 변수를 사용하기 전에 처음으로 값을 저장하는 것
<br>

### 3. 변수의 명명규칙
   1. 대소문자가 구분되며 길이에 제한이 없다.
      - True와 true는 서로 다른 것으로 간주된다.
   2. 예약어를 사용해서는 안 된다.
      - true는 예약어라서 사용할 수 없지만, True는 가능
   3. 숫자로 시작해서는 안 된다.
      - top10은 가능하지만, 7up은 불가능하다.
   4. 특수문자는 '_'dhk '$'만을 허용한다.
      - $harp은 가능하지만, S#arp은 불가능하다.
   - 예약어는 키워드(keywork) 또는 '리져브드 워드(reserved word)'라고 하는데 프로그래밍언어의 구분에 사용되는 단어를 뜻한다.
<br>

### 4. 자바 프로그래머들에게 권장하는 규칙
   1. 클래스 이름의 첫 글자는 항상 대문자로 한다.
      - 변수와 메서드의 이름의 첫 글자는 항상 소문자로 한다.
   2. 여러 단어로 이루어진 이름은 단어의 첫 글자를 대문자로 한다.
      - lastIndexOf, StringBuffer
   3. 상수의 이름은 모두 대문자로 한다. 여러 단어로 이루어진 경우 '_'로 구분한다.
      - PI, MAX_NUMBER
   - 예)
```
int curPos = 0; // 현재 위치(current position)
int lastPos =-1; // 마지막 위치(last position)
```

<br><br><br>
***
<br><br>
# 2. 변수의 타입
### 1. 기본형과 참조형
   - 기본형(primitive type)
      - 논리형(boolean), 문자형(char), 정수형(byte,short,int,long), 실수형(float,double) 계산을 위한 실제 값을 저장한다. 모두 8개
   - 참조형(reference type)
      - 객체의 주소를 저장한다. 8개의 기본형을 제외한 나머지 타입이다.
      - `클래스이름 변수이름;` // 참조변수를 선언, 참조변수의 타입은 클래스의 이름이다.
<br>

### 2. 기본형(primitive type)
   - 논리형 (boolean)
     - true와 false 중 하나를 값으로 갖으며, 조건시과 논리적 계산에 사용된다.
   - 문자형 (char)
     - 문자를 저장하는데 사용되며, 변수에 하나의 문자만 저장할 수 있다.
   - 정수형 (byte, short, int, long)
     - 정수를 저장하는데 사용되며, 주로 int가 사용된다. byte는 이진 데이터를 다룰 때 사용되며, short은 C언어와의 호환을 위해서 추가되었다.
   - 실수형 (float, double)
     - 실수를 저장하는데 사용되며, 주로 double이 사용된다.


|자료형|저장가능한 값의 범위|bit|byte|
|:---:|:---:|:---:|:---:|
|boolean|false, true|8|1|
|char|0 ~ 2<sup>16</sup>-1|16|2|
|byte|-2<sup>7</sup> ~ 2<sup>7</sup>-1|8|1
|short|-2<sup>15</sup> ~ 2<sup>15</sup>-1|16|2|
|int|-2<sup>31</sup> ~ 2<sup>31</sup>-1|32|4|
|long|-2<sup>63</sup> ~ 2<sup>63</sup>-1|64|8|
|float|1.4X10<sup>-45</sup> ~ 3.4X10<sup>38</sup>|32|4|
|double|4.9X10<sup>-324</sup> ~ 1.8X10<sup>308</sup>|64|8|

<br><br>

### 3. 상수와 리터럴(constant & literal)
   - **상수** : 변수와 마찬가지로 '**값을 저장할 수 있는 공간**'이지만, 변수와 달리 한번 값을 저장하면 **다른 값으로 변경할 수 없다.**
      - 상수는 반드시 선언과 동시에 초기화해야 한다.
      - `final int MAX_SPEED = 10;` // MAX_SPEED를 선언 & 초기화
      - 상수의 이름은 모두 대문자로 하는 것이 암묵적인 관례, 여러 단어로 이루어져있는 경우 '_'로 구분
   - **리터럴** : 그 자체로 값을 의미
      - **변수(variable)** : 하나의 값을 저장하기 위한 공간<br>**상수(constant)** : 값을 한번만 저장할 수 있는 공간<br>**리터럴(literal)** : 그 자체로 값을 의미하는 것
      - 예시)<br> int year(변수) = 2022(리터럴);<br>final int MAX_VALUE(상수) =100(리터럴);
   - 리터럴의 타입과 접미사

|종류|리터럴|접미사|
|---|---|---|
|논리형|false, true|없음|
|정수형|123, 0b0101, 077, 0xFF, 100L|L|
|실수형|3.14, 3.0e8, 1.4f, 0x1.0p-1|f,d|
|문자형|'A', '1', '\n'|없음|
|문자열|"ABC", "123", "A", "true"|없음|

```
		long big = 100_000_000_000L; > 100000000000		
		float pi = 3.14f; > 3.14
		double rate = 1.618d; > 1.618
```

|자료형|실수형 리터럴|다른 형태의 동등한 표현|
|---|---|---|
|double|10.|10.0|
|double|0.10|0.10|
|float|10f|10.0f|
|float|3.14e3f|3140.0f|
|double|1e1|10.0|
|double|1e-3|0.001|

- 문자열 + **any type** -> 문자열 + **문자열** -> 문자열<br>**any type** + 문자열 -> **문자열** + 문자열 -> 문자열    
   - System.out.println(7 + 7 + ""); -> 14<br>System.out.println("" + 7 + 7); -> 77

<br><br>

### 4. 형식화된 출력 - printf()

|지시자|설명|
|---|---|
|%b|불리언(boolean) 형식으로 출력|
|%d|10진(decimal) 정수의 형식으로 출력|
|%o|8진(octal) 정수의 형식으로 출력|
|%x,%X|16진(hexa-decimal) 정수의 형식으로 출력|
|%f|부동 소수점(floating-point)의 형식으로 출력|
|%e,%E|지수(exponent) 표현식의 형식으로 출력|
|%c|문자(chararter)로 출력|
|%s|문자열(string)로 출력|

```
		byte b = 1;
		short s = 2;
		char c = 'A';

		int finger = 10;
		long big = 100_000_000_000L;
		long hex = 0xFFFF_FFFF_FFFF_FFFFL;

		int octNum = 010;
		int hexNum = 0x10;
		int binNum = 0b10;

		System.out.printf("b=%d%n", b);
		System.out.printf("s=%d%n", s);
		System.out.printf("c=%c, %d %n", c, (int) c);
		System.out.printf("finger=[%5d]%n", finger);
		System.out.printf("finger=[%-5d]%n", finger);
		System.out.printf("finger=[%05d]%n", finger);
		System.out.printf("big=%d%n", big);
		System.out.printf("hex=%#x%n", hex); // '#'을 사용하면 '16진수 0x, 8진수 0'이 각각 붙는다
		System.out.printf("octNum=%o, %d%n", octNum, octNum);
		System.out.printf("hexNum=%x, %d%n", hexNum, hexNum);
		System.out.printf("binNum=%s, %d%n", Integer.toBinaryString(binNum), binNum);

> b=1
> s=2
> c=A, 65 
> finger=[   10]
> finger=[10   ]
> finger=[00010]
> big=100000000000
> hex=0xffffffffffffffff
> octNum=10, 8
> hexNum=10, 16
> binNum=10, 2
```
```
		String url = "www.codechobo.com";

		float f1 = .10f;
		float f2 = 1e1f;
		float f3 = 3.14e3f;
		double d = 1.23456789;
		
		// %f가 주로 쓰이고, %e는 지수형태로 출력할때, %g는 값을 간략하게 표현할 때 사용
		System.out.printf("f1=%f, %e, %g%n", f1, f1, f1);
		System.out.printf("f2=%f, %e, %g%n", f2, f2, f2);
		System.out.printf("f3=%f, %e, %g%n", f3, f3, f3);

		System.out.printf("d=%f%n", d);
		System.out.printf("d=%14.10f%n", d); // 전체 14자리 중 소수점 아래 10자리 (%전체자리.소수점아래자리f)
		
		System.out.printf("[12345678901234567890]%n");
		System.out.printf("[%s]%n",url); // 문자열의 길이만큼 출력공간을 확보
		System.out.printf("[%20s]%n",url); // 최소 20글자 출력공간 확보(우측정렬)
		System.out.printf("[%-20s]%n",url); // 최소 20글자 출력공간 확보(좌측정렬)
		System.out.printf("[%.8s]%n",url); // 왼쪽에서 8글자만 출력

> f1=0.100000, 1.000000e-01, 0.100000
> f2=10.000000, 1.000000e+01, 10.0000
> f3=3140.000000, 3.140000e+03, 3140.00
> d=1.234568
> d=  1.2345678900
> [12345678901234567890]
> [www.codechobo.com]
> [   www.codechobo.com]
> [www.codechobo.com   ]
> [www.code]
```

<br>

### 5. 화면에서 입력받기 - Scanner

<br><br><br>
---
<br><br>
## 3. 진법

## 4. 기본형(primitive type)

## 5. 형변환
