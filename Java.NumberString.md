# 생활코딩

## 숫자와 문자

### 숫자

* package org.open.javatutorials.numberstring;
*
* public class number {
*	public static void main(String[] args){
*		System.out.println(3+2);
*		System.out.println(6/2);
*			}
* }



### 문자

문자는 A, B, C 같은 최소단위로 Character라 하고, 문자열은 AB와 같은 문자들의 구성으로 String이라 한다. 
문자는 작은 따옴표('')로 표시해야 하고, 문자열은 큰 따옴표("")로 표시해야 한다.
문자열을 작은 따옴표로 표시하면 에러가 발생할 수 있다. 

* package org.open.javatutorials.numberstring;
* 
* public class CharacterString {
* 	public static void main(String[] args) {
* 		System.out.println('생');
*		System.out.println("생활코딩");
* 		System.out.println('생';'활';'코';'딩');
* 에러발생
*
*		System.out.println('생활코딩');
* 에러발생
*	}

