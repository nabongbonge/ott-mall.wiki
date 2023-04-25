# 운영자

## 운영자 가입
> 운영자 가입합니다.
```
POST /api/v1/manager/join
```
### request parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerNm | string | O | N/A | 이름
managerPw | string | O | N/A | 비밀번호
phoneNo | string | O | N/A | 연락처
email | string | O | N/A | 사내 이메일

### response parameter

## 운영자 로그인
> 운영자가 로그인 합니다. 
```
POST /api/v1/manager/logged-in
```
### request parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerPw | string | O | N/A | 비밀번호

### response parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerNm | string | O | N/A | 이름
phoneNo | string | O | N/A | 연락처
email | string | O | N/A | 사내 이메일
상태 | string | O | N/A | 상태


## 운영자 비밀번호 수정
> 운영자 비밀번호를 수정합니다.
```
POST /api/v1/manager/password
```
### request parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerPw | string | O | N/A | 비밀번호
newPassword | string | O | N/A | 새로운 비밀번호

### response parameter

## 운영자 정보 수정
> 운영자 정보를 수정합니다.
```
POST /api/v1/manager/info
```
### request parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerPw | string | O | N/A | 비밀번호
managerNm | string | O | N/A | 이름
phoneNo | string | O | N/A | 연락처
email | string | O | N/A | 사내 이메일

### response parameter
managerId | string | O | N/A | 운영자아아디
managerNm | string | O | N/A | 이름
phoneNo | string | O | N/A | 연락처
email | string | O | N/A | 사내 이메일
상태 | string | O | N/A | 상태

## 운영자 탈퇴
> 사용자 정보를 탈퇴합니다.
```
DELETE /api/v1/manager
```
### request parameter
Param명 | Type | 필수 | Default | 설명
-- | -- | -- | -- | --
managerId | string | O | N/A | 운영자아아디
managerPw | string | O | N/A | 비밀번호

### response parameter