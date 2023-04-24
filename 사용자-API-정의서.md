# 사용자 

## 사용자 가입
> 사용자 가입합니다.
```
POST /api/v1/member/join
```

### request parameter

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
keyword | string | O | N/A | 검색어
sort | string | X | accuracy | 검색 결과 정렬 기준 (accuracy or recency)
offset | integer | X | 1 | 페이지 번호
limit | integer | X | 10 | 한 페이지에 보여질 검색 결과 수

### response parameter

<html>
<body>
<!--StartFragment-->

Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
keyword | string | O | N/A | 검색어
sort | string | X | accuracy | 검색 결과 정렬 기준 (accuracy or recency)
offset | integer | X | 1 | 페이지 번호
limit | integer | X | 10 | 한 페이지에 보여질 검색 결과 수

<!--EndFragment-->
</body>
</html>


## 사용자 로그인
> 사용자가 로그인 합니다. 
```
POST /api/v1/member/logged-in
```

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

## 사용자 수정
> 사용자 정보를 수정합니다.
```
PUT /api/v1/member
```

## 사용자 제거
> 사용자 정보를 제거합니다.
```
DELETE /api/v1/member
```

