### If 조건
* If 값이 true일 때 then 절이 실행된다. If 값이 false 이면 then 절은 실행되지 않는다. 

			if(true) {
				System.out.println(1);
				System.out.println(2);
				System.out.println(3);
				System.out.println(4);
				}
			System.out.println(5); // 1, 2, 3, 4, 5가 출력됨 
		}


			if(false) {
				System.out.println(1);
				System.out.println(2);
				System.out.println(3);
				System.out.println(4);
				}
			System.out.println(5); // 5만이 출력 됨 
		}

### else if 조건 
* If 절을 이용해서 true / false일 경우의 값을 설정할 수 있지만, else if 조건을 이용하면, 더 간단하게 true / false의 값을 설정할 수 있다. 


			if(true) {}
			if(false) {}
			// else를 사용하면, if를 두 번 작성하지 않아도 된다. 


			if(true) {
				System.out.println(1);
				} else {
					System.out.println(2); //1이 출력된다
				}
			
			if(false) {
				System.out.println(1);
				} else {
					System.out.println(2); //2가 출력된다
		


