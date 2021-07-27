## ❗️바로가기

* <a href="#로그인-API">로그인</a>  

* <a href="#로그아웃-API">로그아웃</a> 

* <a href="#회원가입-API">회원가입</a>  
  
* <a href="#로그인-확인-API">로그인 확인</a>   
---

### **로그인 API**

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
{ 
  success: true 
}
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

---

### **회원가입 API**

- Request

**URL :** /register

**Method :** POST

**Content-type :** application/json; 

```jsx
{
  id: String,
  name: String,
  password: String,
}
```

- Response

status

> 성공 : 200(OK)
실패 : 400(Bad Request)

- 성공

```jsx

{
  success: true, 
}
```

- 실패

```jsx
//데이터베이스에 저장되지 못한 경우.
{
  success: false,
  msg: err,
}
```
---

### 로그인 확인 **API**

- Request

**URL :** /loginCheck

**Method :** GET

- Response

status

> 성공 : 200(OK)
실패 : 401(Unauthorized)

- 성공

```jsx

{
  success: true, 
  name: user.id
}
```

- 실패

```jsx
{
  success: false
}
```

---

### 로그아웃 **API**

- Request

**URL :** /logout

**Method :** GET

- Response

status

> 성공 : 200(OK)

- 성공

```jsx

{
  success: true
}
```
