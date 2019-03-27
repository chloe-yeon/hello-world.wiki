# 생활코딩

## 숫자와 문자

### 숫자

		package org.open.javatutorials.numberstring;
		 public class number {
			public static void main(String[] args){
				System.out.println(3+2);
				System.out.println(6/2);
					}
 		}



### 문자

문자는 A, B, C 같은 최소단위로 Character라 하고, 문자열은 AB와 같은 문자들의 구성으로 String이라 한다. 
문자는 작은 따옴표('')로 표시해야 하고, 문자열은 큰 따옴표("")로 표시해야 한다.
문자열을 작은 따옴표로 표시하면 에러가 발생할 수 있다. 

		package org.open.javatutorials.numberstring;
 		public class CharacterString {
 			public static void main(String[] args) {
 				System.out.println('생');
				System.out.println("생활코딩");
 				System.out.println('생';'활';'코';'딩'); 에러발생
				System.out.println('생활코딩'); 에러발생
			}


문자열에 큰 따옴표("")를 넣기 위해선 문장이 시작하는 큰 따옴표 앞과 문장이 끝나는 큰 따옴표 뒤, 두 곳에 역 슬레쉬를 넣을 것.  

		System.out.println("/"HelloWorld/""}
		System.out.println("egoing said \"Welcome programing world\"");



문자열 간 줄을 나누고 싶으면 \n 을 넣을 것 

		System.out.println("egoing said \n\"Welcome programing world\"");
		System.out.println("HTML\nCSS\nJavaScript\n");