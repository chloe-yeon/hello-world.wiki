### If Condition

## If 조건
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

## else  
* If 절을 이용해서 true / false일 경우의 값을 설정할 수 있지만, else를 이용하면, 더 간단하게 true / false의 값을 설정할 수 있다. 


			if(true) {
				System.out.println(1);
				} else {
					System.out.println(2); //1이 출력된다
				}
			
			if(false) {
				System.out.println(1);
				} else {
					System.out.println(2); //2가 출력된다


## else if 
* if가 false일 때 else if 혹은 else로 가는데, else if는 true일 경우 실행, else는 false일 때 실행 
* else if는 여러번 나올 수 있음 
* else는 else if보다 나중에 나와야 함
* else와 else if는 생략이 가능함 


			if(false) {System.out.println(1); // 무시 
			} else if(true) {System.out.println(2); // 실행  
			} else if(true) {System.out.println(3); // 무시 
			} else {
				System.out.println(4); // 무시
			} // 2가 출력 됨, ture가 있는 if의 값이 출력된다. 



			if(false) {System.out.println(1); // 무시
			} else if(false) {System.out.println(2); // 무시 
			} else if(true) {System.out.println(3); // 실행  
			} else {
				System.out.println(4); // 무시
			} // 3이 출력 됨, ture가 있는 if의 값이 출력된다. 



			if(false) {System.out.println(1); // 무시 
			} else if(false) {System.out.println(2); // 무시
			} else if(false) {System.out.println(3); // 무시
			} else 
				System.out.println(4); // 실행
			} // 모두 false가 되어 마지막 else의 것만 실행이 되어 4가 출력 됨

