# 객체 지향 프로그래밍 기초
## 자바 01 
1. 자바 환경 설정
* 자바 다운 : https://www.oracle.com/kr/java/technologies/downloads/#jdk22-windows
* 이클립스 다운 : https://www.eclipse.org/downloads/
2. 자바 사용 
* Class 파일 실행 : 자바 프로그램은 클래스 파일(.class)로 실행 파일명은 대문자로 작성
* 패키지 선언 : 자바 파일의 맨 위에 패키지를 선언 패키지는 입 출력 클래스의 집합을 의미
* 클래스 선언 : 클래스는 대문자로 시작하여 선언 클래스는 코드 구조를 담당하며, 슈퍼 클래스(상위 클래스)를 의미
* 객체 표현 : 객체는 소문자로 시작하여 특정 클래스의 인스턴스를 의미
* 메소드 (함수) : 클래스 내에 정의된 함수
* 실행문 변수선언 변수값 저장, 메소드 호출에 해당하는 코드로 실행문 끝에는 세미콜론(;)을 사용
* [첫번째 예제]( https://github.com/Lee-HS357/24_HRD_JAVA/blob/main/Hello.java)
3. 자바 변수 자료형 
* 정수형 데이터 타입
> int : 4바이트 크기
* 실수형 데이터 타입
> * float : 값 뒤에 f를 붙여서 표현하며, 4바이트 크기
> * double : 기본형으로 사용되며, 8바이트 크기
* 문자형 데이터 타입
> char :  2바이트 크기
* 문자열 데이터 타입(기본 타입)
> String : 자바에서는 문자열을 다룰 때 String 클래스를 주로 사용 객체로 취급
* [두번째 예제](https://github.com/Lee-HS357/24_HRD_JAVA/blob/main/VarTest1.java)
* 캐스팅 연산자 : 큰 타입을 작은 타입으로 변환할 때 사용
* 작은 허용 범위 타입 = 큰 허용 범위 타입
* [세번째 예제](https://github.com/Lee-HS357/24_HRD_JAVA/blob/main/VarTest2.java)
* Integer.parseInt : 문자열을 정수로 변환하는 자바 메서드
4. 자바 입출력 
* 참조형 변수: 클래스나 인터페이스를 기반으로 한 변수
* 형식: 클래스이름 변수명 = new 클래스이름()
> 예) Scanner scan = new Scanner(System.in)
* [네번째 예제](https://github.com/Lee-HS357/24_HRD_JAVA/blob/main/VarTest4.java)
## 자바02
1. 연산자 
> * 산술 연산자 *(곱셈) /(나눗셈) %(나머지) +(덧셈) -(뺄셈)
> * 관계 연산자 < > <= => ==(같다) !=(같지 않다)
> * 비트 연산자 &(비트 AND) ^(비트 XOR) |(비트 OR)
> * 논리 연산자 &&(논리 AND) ||(논리 OR)
2. 조건문
>*  if문
>*  switch문
3. 반복문(초기값, 조건식, 증감식)
> * for문
> * while문
> * do-while문
4. 참조타입 
> * 배열: 여러 값을 저장하는 데이터 구조
> * 열거형: 고정된 상수 집합을 정의
> * 클래스: 객체의 설계도, 속성과 동작을 정의
> * 인터페이스: 클래스가 구현해야 할 메서드 집합을 정의
5. 메모리 관리
> * 스택: 지역 변수 저장 (예: 메서드 내의 변수, for문 안의 변수)
> * 힙: 객체와 배열을 위한 메모리 공간 할당 (예: new 연산자로 생성된 객체의 주소)
* [예제](https://github.com/Lee-HS357/24_HRD_JAVA/tree/main/day02)
## 기타 
* 프로그램어스 https://programmers.co.kr/
* 코드업 https://codeup.kr/