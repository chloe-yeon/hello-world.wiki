### 데이터 타입
* byte 
* int 
* long

		package java_study;
	
		public class Data {
	
		public static void main(String[] args) {
			System.out.println("hello");
			int a;
			a = 100;
			System.out.println(a+100);
			
			double b;
			b = 1.1;
			System.out.println(b+1.1); //2.2
			
			String c;
			c = "you";
			System.out.println("b+you");
			System.out.println(b+"you");
			
			byte d;
			d = 120;
		
			int f; // 특별한 일 없으면 'int'를 사용하면 된다. 
			f = 1;
		
			float g; // float은 실수를 위한 것으로, 변수를 float형으로 변경, 실수 뒤에 f를 붙히면 됨 (float 데이터 타입이라고 명시한 것) 
			g = 2.2f;
			
			double h; // 2.2 실수는 데이터 타입이 double형 
			h = 2.2; 
			
			double I = 1.5; // 변수 및 상수 모두 데이터 타입이 있음 
			
			int J = 2147483647; // int는 2147483647까지만 표현할 수 있음
			
			long K = 2147483648L; // 데이터타입이 int이기 때문에 long으로 변경하기 위해서 L을 붙힘  (데이터타입을 명시하기 전엔 기본 int이지만, byte는 명시하지 않아도 됨) 
		
			
		}
	
	}
