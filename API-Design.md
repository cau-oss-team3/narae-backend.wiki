# Back-End API Design

## Auth

### 1.1 login

<details>
 <summary><code>POST</code> <code><b>/auth/login</b></code> <code>Login</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | email      |  required | string   | 이메일  |
> | password      |  required | string   | 비밀번호  |


##### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "token": "string" 
}
```
description
> 로그인 성공

###### `401`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 틀린 비밀번호

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 이미 있는 ID => 로그인 

> 없는 ID => 회원가입

</details>

### 1.2 logout

<details>
 <summary><code>POST</code> <code><b>/auth/logout</b></code> <code>Logout</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | 토큰  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|


##### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
}
```
description
> 로그인 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

</details>

---
### Template

<details>
 <summary><code>(POST, GET, PUT, DELECT)</code> <code><b>/URL</b></code> <code>기능명</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | headername1      |  required | string   | 설명  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | parameter1      |  required | string   | 설명  |
> | parameter2      |  required | string   | 설명  |


##### Responses

###### `200`
response
```json
{ 
   "parameter1": "string", 
   "parameter2": "string"
}
```
description
> ~ 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> Template 출처
> - https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6#file-beautiful-rest-api-docs-in-markdown-md

</details>
