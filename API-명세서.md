
**로그인 API**

- Request

**URL :** /login

**Method :** POST

**Content-type :** application/json; 

```jsx
{
	id: String,
	pasword: String,
}
```

- 예시

```jsx
{
	id: "jisu",
	pasword: "12345"
}
```

- Response

**status**

> 성공 : 200(OK)
실패 : 401(unauthorized)

Content-type : application/json;

- 성공

```jsx
{ success: true }
```

- 실패

```jsx
//존재하지 않는 아이디를 입력한 경우
{ 
	success: false,
	msg: "존재하지 않는 아이디입니다."
}

//비밀번호가 틀린 경우
{ 
	success: false,
	msg: "비밀번호가 틀렸습니다."
}
```