# **1771468_변세림**

## **[DoRegister.java]**

- "registerForm"에서 받아온 정보를 customer에 저장해주는 역할을 한다.
		
			`Customer customer = new Customer(request.getParameter("id")
					,request.getParameter("password")
					,request.getParameter("name")
					,request.getParameter("gender")
					,request.getParameter("email")
					);
			
			service.addCustomer(customer);
	          request.setAttribute("customer", customer);`


- id와 password가 빈칸이거나 혹은 중간에 공백이 있을 경우 error창이 뜬다.

		`if(id.indexOf(" ") != -1 || password.indexOf(" ") != -1) {
			page="/view/error.jsp";
		}


		if(id.isEmpty() || password.isEmpty()) {
			page="/view/error.jsp";
		}`

- 이름, 이메일, 성별은 입력을 하지 않아도 회원가입이 가능하다.

- 회원가입이 끝났다면 register버튼을 누르고 "registerSuccess" 페이지로 이동한다.


## **[registerForm]**
- 아이디, 비밀번호, 이름, 성별, 이메일을 입력할 수 있는 폼이다.
![](file:///C:/Users/serim/Desktop/form.PNG)

## **[registerSuccess]**
- 회원가입에 성공했을 경우 뜨는 창으로 본인이 가입시 적은 정보를 확인할 수 있다.