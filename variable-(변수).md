# 변수 
## 정수 
		package java_study;
		public class change_number {
			public static void main(String[] args) {
				int a;
				a = 1;
				System.out.println(a+1);
		
				a =2;
				System.out.println(a+1); 
			}
		}


## 실수
		package java_study;
		public class change_number {
			public static void main(String[] args) {
				double b;
				b = 1.1;
				System.out.println(b+1.1);
			}
		}

* int는 정수, double은 실수를 정의 


## 문자 변수

	package java_study;

	public class change_number {
		public static void main(String[] args) {
			String a, b;
			a = "coding";
			b = "everybody";
					System.out.println(a+b);
							
		
		}
	}



## 종합 변수 

	package java_study;
	
	public class change_number {
		public static void main(String[] args) {
			int a;
			a = 100; 
			System.out.println(a+10);
			System.out.println((a+10)/10);
			
			double b;
			b = 1.1; 
			System.out.println(b+10);
			System.out.println((b+1000)/2);
			
			String c, d, e;
			c = "홍보람";
			d = "유빈규"; 
			e = "연지영";
			System.out.println(c+d+e);
			// 바보
			/* 바보?
			 * 바봉
			 * ㅎㅎ
			 */
		}
	}



## 주석
* 한 줄 주석은 // 
* 여러 줄 주석은 /* 주석내용 */

			/* 
			 * 바보?
			 * 바봉
			 * ㅎㅎ
			 */

* JavaDoc 주석 /** 주석내용 */  → 주석의 내용을 문서로 만들어줌  

			/** 
			 * prints an integer and then terminate the line. This method behaves as 
			 * though it invokes <code>{@link print(int)}</code> and then 
			 * <code>{@link #println()}</code>. 
			 *
			 * @param x The <code>int</code> to be printed. 
			 */
