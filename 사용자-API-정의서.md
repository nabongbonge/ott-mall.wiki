# 사용자 

## 사용자 가입
> 사용자 가입합니다.
```
POST /api/v1/member/join
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberId | string | O | N/A | 사용자 ID
memberNm | string | O | N/A | 사용자 명
memberPw | string | O | N/A | 사용자 패스워드
cfmmemberPw | string | O | N/A | 사용자 패스워드 확인
email    | string | O | N/A | 이메일

### response parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberToken | string | O | N/A | 사용자 토큰


## 사용자 로그인
> 사용자가 로그인 합니다. 
```
POST /api/v1/member/logged-in
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberId | string | O | N/A | 사용자 ID
memberPw | string | O | N/A | 사용자 패스워드

### response parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberToken | string | O | N/A | 사용자 토큰

## 사용자 수정
> 사용자 정보를 수정합니다.
```
PUT /api/v1/member
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberToken | string | O | N/A | 사용자 토큰

## 사용자 제거
> 사용자 정보를 제거합니다.
```
DELETE /api/v1/member
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
memberToken | string | O | N/A | 사용자 토큰


## 사용자 OTP 인증
> 사용자 OTP 를 인증합니다
```
POST /api/v1/member/otp
```



## 사용자 OTP 발급
> 사용자 OTP 를 발급합니다
```
GET /api/v1/member/otp/{email}
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
email| string | O | N/A | 이메일



