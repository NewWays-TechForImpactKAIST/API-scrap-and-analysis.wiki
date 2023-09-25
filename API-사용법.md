
# data.go.kr
## API키
### 1. 발급
[중앙선거관리위원회 후보자 정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000908) 등 해당 API 사이트에서 활용신청 > 로그인 (아이디 없으면 회원가입) > 발급사유 등 입력 > Encode, Decode키 중 Decode키 사용

### 2. 여기 코드에서 사용
./mykey.py에다 다음과 같이 쓴다 : `serviceKey = '(키)'`

## 상세 (코드 등)
### 예비후보자, 후보자 데이터 API path
`getPoelpcddRegistSttusInfoInqire`가 후보자 데이터를 가져오는 API이며, 후보자 등록이 개시되면 예비후보자 정보 조회는 막는다.

출처 : [중앙선거관리위원회 후보자 정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000908) 의 참고문서
### 선거종류코드
(0) 대표선거명 (1)대통령,(2)국회의원,(3)시도지사,(4)구시군장,(5)시도의원,**(6)구시군의회의원**, (7)국회의원비례대표,(8)광역의원비례대표,**(9)기초의원비례대표**,(10)교육의원,(11)교육감

출처 : [중앙선거관리위원회 코드정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000897) 의 참고문서 (.hwp)
## 기타 여러 사용법
https://bigdata-doctrine.tistory.com/17 참고하면 좋지 않을까?

