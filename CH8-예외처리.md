# 1. 예외처리
### 1.1 프로그램 오류
- 컴파일 에러 : 컴파일 시에 발생하는 에러
- 런타임 에러 : 실행 시에 발생되는 에러
- 논리적 에러 : 실행은 되지만, 의도와 다르게 동작하는 것
- 에러(error) : 프로그램 코드에 의해서 수습될 수 없는 심각한 오류
- 예외(exception) : 프로그램 코드에 의해서 수습될 수 있는 다소 미약한 오류

<br><br><br>

### 1.2 예외 클래스의 계층 구조

<img src="https://media.vlpt.us/images/kdhyo/post/4af79504-4bf3-49b1-8379-28f5cdbbed3e/2019-03-02-java-checked-unchecked-exceptions-1.png" width="80%" height="80%">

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
```
package CH8;

public class Test5_exception {
	public static void main(String[] args) {
		try {
			Exception e = new Exception("고의로 발생시켰음.");
			throw e; // 예외를 발생시킴
//			throw new Exception("고의로 발생시켰음."); // 위의 두 줄을 한 줄로 줄여 쓸 수 있다.
		}catch(Exception e) {
			System.out.println("에러 메시지 : " + e.getMessage());
			e.printStackTrace();
		}
		System.out.println("프로그램이 정상 종료되었음");
	}
}

> 에러 메시지 : 고의로 발생시켰음.
> java.lang.Exception: 고의로 발생시켰음.
	at CH8.Test5_exception.main(Test5_exception.java:6)
> 프로그램이 정상 종료되었음
```

<br><br><br>

### 1.7 메서드에 예외 선언하기
```
public class Test8 {
	public static void main(String[] args) {
		method();
	}
	
	static void method() {
		try {
			throw new Exception();
		}catch(Exception e) {
			System.out.println("method메서드에서 예외가 처리되었습니다.");
			e.printStackTrace();
		}
	}
}

> method메서드에서 예외가 처리되었습니다.
> java.lang.Exception
	at CH8.Test8.method(Test8.java:10)
	at CH8.Test8.main(Test8.java:5)
```
```
public class Test8 {
	public static void main(String[] args) {
		try {
			method();
		} catch (Exception e) {
			System.out.println("main메서드에서 예외가 처리되었습니다.");
			e.printStackTrace();
		}
	}

	static void method() throws Exception {
		throw new Exception();
	}
}

> main메서드에서 예외가 처리되었습니다.
> java.lang.Exception
	at CH8.Test8.method(Test8.java:14)
	at CH8.Test8.main(Test8.java:6)
```
```
import java.io.File;

public class Test6_exception {
	public static void main(String[] args) {
		// command Line에서 입력받은 값을 이름으로 갖는 파일을 생성한다.
		File f = createFile("파일이름.txt");
		System.out.println(f.getName() + " 파일이 성공적으로 생성되었습니다.");
	} // main메서드의 끝

	static File createFile(String fileName) {
		try {
			if (fileName == null || fileName.equals(""))
				throw new Exception("파일이름이 유효하지 않습니다.");
		} catch (Exception e) {
			// fileName이 부적절한 경우, 파일 이름을 '제목없음.txt'로 한다.
			fileName = "제목없음.txt";
		} finally {
			File f = new File(fileName); // File클래스의 객체를 만든다.
			createNewFile(f); // 생성된 객체를 이용해서 파일을 생성한다.
			return f;
		}
	} // createFile메서드의 끝

	static void createNewFile(File f) {
		try {
			f.createNewFile(); // 파일을 생성한다.
		} catch (Exception e) {
		}
	} // createNewFile메서드의 끝
}

> 파일이름.txt 파일이 성공적으로 생성되었습니다.
```
```
import java.io.File;

public class Test7_methodException {
	public static void main(String[] args) {
		try {
			File f = createFile("가나다.txt");
			System.out.println(f.getName() + "파일이 성공적으로 생성되었습니다.");
		}catch(Exception e) {
			System.out.println(e.getMessage() + " 다시 입력해 주시기 바랍니다.");
		}
	}
	
	static File createFile(String fileName) throws Exception{
		if(fileName==null || fileName.equals(""))
			throw new Exception("파일이름이 유효하지 않습니다.");
		File f = new File(fileName); // File클래스의 객체를 만든다.
		// File객체의 createNewFile메서드를 이용해서 실제 파일을 생성한다.
		f.createNewFile();
		return f; // 생성된 객체의 참조를 반환한다.
	} // createFile메서드의 끝
}

> 가나다.txt파일이 성공적으로 생성되었습니다.
```

<br><br><br>

### 1.8 finally 블럭
- finally블럭은 예외의 발생여부에 상관없이 실행되어야할 코드를 포함시킬 목적으로 사용
```
public class Test9_finally {
	public static void main(String[] args) {
		// method()은 static메서드이므로 인스턴스 생성없이 직접 호출이 가능하다.
		Test9_finally.method();
		System.out.println("method()의 수행을 마치고 main메서드로 돌아왔습니다.");
	}

	static void method() {
		try {
			System.out.println("method()이 호출되었습니다.");
			return; // 현재 실행 중인 메서드를 종료한다.
		} catch (Exception e) {
			e.printStackTrace();
		} finally {
			System.out.println("method()의 finally블럭이 실행되었습니다.");
		}
	}
}

> method()이 호출되었습니다.
> method()의 finally블럭이 실행되었습니다.
> method()의 수행을 마치고 main메서드로 돌아왔습니다.
```

<br><br><br>

### 1.9 자동 자원 반환 -try-with-resources
```
public class Test10 {
	public static void main(String[] args) {
		// close()에서만 예외가 발생                
		try(CloseableResource cr = new CloseableResource()){
			cr.exceptionWork(false); // 예외가 발생하지 않는다.
		}catch(WorkException e) {
			e.printStackTrace();
		}catch(CloseException e) {
			e.printStackTrace();
		}
		System.out.println();

		// exceptionWork()와 close()에서 예외가 발생 -> '억제된(suppressed)'
		try(CloseableResource cr = new CloseableResource()){
			cr.exceptionWork(true); // 예외가 발생한다.
		}catch(WorkException e) {
			e.printStackTrace();
		}catch(CloseException e) {
			e.printStackTrace();
		}		
	}
}

class CloseableResource implements AutoCloseable{
	public void exceptionWork(boolean exception) throws WorkException{
		System.out.println("exceptionWork("+exception+")가 호출됨");
		
		if(exception)
			throw new WorkException("WorkException발생!!!");
	}
	
	public void close() throws CloseException{
		System.out.println("Close()가 호출됨");
		throw new CloseException("CloseException발생!!!");
	}
}

class WorkException extends Exception{
	WorkException(String msg){
		super(msg);
	}
}

class CloseException extends Exception{
	CloseException(String msg){
		super(msg);
	}
}

> exceptionWork(false)가 호출됨
> Close()가 호출됨
> CH8.CloseException: CloseException발생!!!
	at CH8.CloseableResource.close(Test10.java:34)
	at CH8.Test10.main(Test10.java:7)

> exceptionWork(true)가 호출됨
> Close()가 호출됨
> CH8.WorkException: WorkException발생!!!
	at CH8.CloseableResource.exceptionWork(Test10.java:29)
	at CH8.Test10.main(Test10.java:15)
	Suppressed: CH8.CloseException: CloseException발생!!!
		at CH8.CloseableResource.close(Test10.java:34)
		at CH8.Test10.main(Test10.java:16)
```

<br><br><br>

### 1.10 예외 되던지기
```
public class Test11 {
	public static void main(String[] args) {
		try {
			method();
		}catch(Exception e) {
			System.out.println("main메서드에서 예외가 처리되었습니다.");
		}
	}
	
	static void method() throws Exception{
		try {
			throw new Exception();
		}catch(Exception e) {
			System.out.println("method메서드에서 예외가 처리되었습니다.");
			throw e; // 다시 예외를 발생시킨다.
		}
	}
}

> method메서드에서 예외가 처리되었습니다.
> main메서드에서 예외가 처리되었습니다.
```
