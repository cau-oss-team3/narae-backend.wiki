# Back-End API Design

## Auth

### 1.1 login
> `POST` + `/auth/login`

#### Body
header
```
```

object
```
{
    email: string, 
    password: string
}
```

#### 성공
> 로그인 성공 

- code: 200
- Content: 
```
{ 
    isSuccess: true, 
    token: string 
}
```

- 틀린 비밀번호
code: 401
Content: 
```
{
    isSuccess: false, 
    err: string
}
```

- 서버오류 <br>code: 500<br>Content: <br>`{ isSuccess: false, err: string }`
- email로 로그인 또는 회원가입 구분 <br><br>* 이미 있는 회원 => 로그인 <br><br>* 신규회원 => 회원가입|

### 1.2 logout

|logout|/auth/logout|POST| |header: <br>`{ Authorization: string(token) }` <br><br>object: ` `|- 로그아웃 성공 <br>code: 200<br>Content: <br>`{ isSuccess: true }`|- 서버오류 <br>code: 500<br>Content: <br>`{ isSuccess: false, err: string }`| |

---

|Name|URL|Method|URL Params|Data Params|Success Response|Error Response|etc|
|------|---|---|---|---|---|---|---|
|login|/auth/login|POST| |header: ` ` <br><br>object: <br>`{ email: string, password: string }`|- 로그인 성공 <br>code: 200<br>Content: <br>`{ isSuccess: true, token: string }`|-틀린 비밀번호 <br>code: 401<br>Content: <br>`{ isSuccess: false, err: string }`<br><br>- 서버오류 <br>code: 500<br>Content: <br>`{ isSuccess: false, err: string }`|- email로 로그인 또는 회원가입 구분 <br><br>* 이미 있는 회원 => 로그인 <br><br>* 신규회원 => 회원가입|
|logout|/auth/logout|POST| |header: <br>`{ Authorization: string(token) }` <br><br>object: ` `|- 로그아웃 성공 <br>code: 200<br>Content: <br>`{ isSuccess: true }`|- 서버오류 <br>code: 500<br>Content: <br>`{ isSuccess: false, err: string }`| |

### Users

...

### Chat

...


### Template 출처
- https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6#file-beautiful-rest-api-docs-in-markdown-md