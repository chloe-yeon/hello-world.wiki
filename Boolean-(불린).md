### Boolean
## Equal Demo 
# 비교 연산자는 Equal(=)이 두 개(==)가 들어간다. 
> 좌항 == 우항 // 좌항과 우항의 값을 비교 
> 좌항 = 우항 // 좌항의 값을 우항에 대입하는 것으로 유의 할 것 

			// Boolean은 참(Ture), 거짓 (False)의 두 값을 가지고 있다. 
			System.out.println(1 == 2); // False
			System.out.println(1 == 1); // Ture
		
 			// 동등비교 연산은 숫자에만 적용되는 것이 아닌, 문자에 대해서도 적용된다. 
			System.out.println("one"=="two"); // Flase 
			System.out.println("one"=="one"); // Ture

## Not Equal Demo 

			//!=에서 !는 부정의 의미로 !=는 "같지 않다"의 의미이다. 
			System.out.println(1 != 2); // Ture
			System.out.println(1 != 1); // False
			System.out.println("one"!="two"); // Ture
			System.out.println("one"!="one"); // False


## Greater than Demo
			// >는 좌항이 우항보다 크다면 참, 그렇지 않다면 거짓임을 알려주는 연산자다. '<'는 반대의 의미이다. 
			System.out.println(10>20); //False
			System.out.println(10>2); //Ture
			System.out.println(10>10); //False
		

## String Demo 
			// .equals 
			// 문자열을 비교할 때는 .equal을 사용한다. 
			String a = "Hello world";
			String b = new String ("Hello world"); 
			System.out.println(a == b); // 좌항의 a와 우항의 b를 비교하면 Ture가 아닌 False가 됨
			System.out.println(a.equals(b)); // Ture 
		
				