# 1. 예외처리
### 1.1 프로그램 오류
- 컴파일 에러 : 컴파일 시에 발생하는 에러
- 런타임 에러 : 실행 시에 발생되는 에러
- 논리적 에러 : 실행은 되지만, 의도와 다르게 동작하는 것
- 에러(error) : 프로그램 코드에 의해서 수습될 수 없는 심각한 오류
- 예외(exception) : 프로그램 코드에 의해서 수습될 수 있는 다소 미약한 오류

<br><br><br>

### 1.2 예외 클래스의 계층 구조

<img src="https://media.vlpt.us/images/kdhyo/post/4af79504-4bf3-49b1-8379-28f5cdbbed3e/2019-03-02-java-checked-unchecked-exceptions-1.png" width="60%" height="60%">

<br>

- Exception클래스들 
> 사용자의 실수와 같은 외적인 요인에 의해 발생하는 예외
- RuntimeException클래스들
> 프로그래머의 실수로 발생하는 예외

<br><br><br>

### 1.3 예외처리하기 -try - catch문
```
package CH8;

public class Test1_exception {
	public static void main(String[] args) {
		int number = 100;
		int result = 0;
		
		for(int i=0;i<10;i++) {
			try {
				result = number / (int)(Math.random()*10);
				System.out.println(result);
			}catch(ArithmeticException e) {
				System.out.println("0");
			}
		}
		
	}
}

> 50
> 0
> 11
> 100
> 12
> 16
> 20
> 11
> 16
> 0
```

<br><br><br>

### 1.4 try-catch문에서의 흐름
- try블럭 내에서 예외가 발생한 경우
   - 발생한 예외와 일치하는 catch블럭이 있는지 확인한다.
   - 일치하는 catch블럭을 찾게 되면, 그 catch블럭 내의 문장들을 수행하고 전체 try-catch문을 빠져나가서 그 다음 문장을 계속해서 수행한다.
   - 만일 일치하는 catch블럭을 찾지 못하면, 예외는 처리되지 못한다.
- try블럭 내에서 예외가 발생하지 않은 경우
   - catch블럭을 거치지 않고 전체 try-catch문을 빠져나가서 수행을 계속한다.

```
package CH8;

public class Test2_exception {
	public static void main(String[] args) {
		System.out.println(1);
		System.out.println(2);
		try {
			System.out.println(3);
			System.out.println(0/0);
			System.out.println(4); // 실행되지 않는다.
		}catch(ArithmeticException ae) {
			System.out.println(5); 
		}
		System.out.println(6);
	}
}

> 1
> 2
> 3
> 5
> 6
```

<br><br><br>

### 1.5 예외의 발생과 catch블럭
```
package CH8;

public class Test3_exception {
	public static void main(String[] args) {
		System.out.println(1);
		System.out.println(2);
		try {
			System.out.println(3);
			System.out.println(0/0); // 예외발생!
			System.out.println(4);
		}catch(ArithmeticException ae) {
			if(ae instanceof ArithmeticException)
				System.out.println("true");
			System.out.println("ArithmeticException");
		}catch(Exception e) { // ArithmeticException을 제외한 모든 예외가 처리된다.
			System.out.println("Exception");
		}
		System.out.println(6);
	}
}

> 1
> 2
> 3
> true
> ArithmeticException
> 6
```

<br><br>

- printStackTrace() : 예외발생 당시의 호출스택에 있었던 메서드의 정보와 예외 메시지를 화면에 출력한다.
- getMessage() : 발생한 예외클래스의 인스턴스에 저장된 메시지를 얻을 수 있다.
```
package CH8;

public class Test4_exception {
	public static void main(String[] args) {
		System.out.println(1);
		System.out.println(2);
		try {
			System.out.println(3);
			System.out.println(0/0);
			System.out.println(4);
		}catch(ArithmeticException ae) {
			ae.printStackTrace();
			System.out.println("예외메세지 : " + ae.getMessage());
		}
		System.out.println(6);
	}
}

> 1
> 2
> 3
> java.lang.ArithmeticException: / by zero
	at CH8.Test4_exception.main(Test4_exception.java:9)
> 예외메세지 : / by zero
> 6
```

<br><br>

- 멀티 catch블럭
```
                try {
			...
		}catch(ExceptionA e) {
			e.printStackTrace();
		}catch(ExceptionB e2) {
			e2.printStackTrace();
		}
===================== 같다 ========================		
		try {
			...
		}catch(ExceptionA | ExceptionB e) {
			e.printStackTrace();
		}
```

<br><br><br>

### 1.6 예외 발생시키기
- 먼저, 연산자 new를 이용해서 발생시키려는 예외 클래스의 객체를 만든 다음
   - Exception e = new Exception("고의로 발생시켰음");
- 키워드 throw를 이용해서 예외를 발생시킨다.
   - throw e;