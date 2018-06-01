# 구구단

* 구구단 프로그램을 구현하고 실행하는 방법
* 프로그래밍 구현시 단축키를 사용하는 방법
* 변수, 데이터 타입, 반복문, 조건문을 사용하는 방법
* 배열, 메소드, 클래스를 활용해 프로그래밍하는 방법


***


### 1. 단축키

1. ctrl + N : Create new project, class
2. ctrl + F11 : 실행(run)
3. ctrl + alt + 아래/위 화살표 : 한 줄 복사
4. alt + 아래/위 화살표 : 한 줄 이동
5. Sysout + ctrl + space : System.out.println();


### 2. 변수 설정, 값 입력 받기

```
import java.util.Scanner;
public class Gugudan {
	public static void main(String[] args) {
		//3, 4단(값 입력 받기)	
		System.out.print("input number: ");
		Scanner scanner = new Scanner(System.in);
		int num = scanner.nextInt();
		
		int result = num * 2;
		System.out.println(result);
	}
}
```

### 3. 반복문
* while문

```
		//5단(While문 연습)
		int i = 1;
		int output = 1;
		while (i<10) {
			//곱셈 결과 출력
			//i 값을 1 증가
			output = i*5;
			i++;
			System.out.println(output);
		}
```

* for문
```
                //6단(for문 연습)
		int out=0;
		for(int j = 1; j <10; j++) {
			out = j*6;
			System.out.println(out);
		}
```

### 4. 조건문
* if문
```
		//7단(if문 연습)
		System.out.print("구구단 중 출력할 단은? : ");
		Scanner sc = new Scanner(System.in);
		int n = sc.nextInt();
		
		//구구단 출력하는 예제 구현
		//입력한 숫자 값이 2이상, 9이사인지 확인		
		if (n < 2) {
			//사용자에게 에러 메시지 출력
			System.out.println("2보다 큰 숫자를 입력하세요.");
		}
		else if(n >9) {
			//사용자에게 에러 메시지 출력
			System.out.println("9보다 작은 숫자를 입력하세요.");
		}
		else {
			//n에 해당하는 구구단 계산 결과 출력
			for(int k =1; k <10; k++) {
				int result = n*k;
				System.out.println(result);
			}
```
