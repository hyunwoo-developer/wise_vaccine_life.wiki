## 회원가입
> Context-type: application/json
```http
POST account/signup
```

#### Request

```json
{
    "name": "김현우",
    "email": "test@tester.com",
    "password": "1234!"
}
```

#### Response
> Success :200
```json
{
    "message": "회원가입 완료"
}
```
> Fail : 400 정보들을 입력하지 않았을때
```json
{
    "message": "필수 정보를 입력하세요."
}

```
> Fail : 500 duplication email 이메일이 중복일때
```json
{
    "message": "이미 존재하는 이메일입니다."
}
```