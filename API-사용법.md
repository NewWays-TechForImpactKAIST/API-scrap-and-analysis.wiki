
# data.go.kr
## 발급법
https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000908 에서 활용신청 > 로그인 (아이디 없으면 회원가입) > 발급사유 등 입력 > Encode, Decode키 중 Decode키 사용 (현재까지는 그렇습니다)

## ./mykey.py 예시
serviceKey = '(키)'

## API Path
### 예비후보자, 후보자 데이터 API path
getPoelpcddRegistSttusInfoInqire 가 후보자 데이터를 가져오는 API

API 명세서에 따르면, 후보자 등록이 개시되면 예비후보자 정보 조회는 막는다
![image](https://github.com/NewWays-TechForImpactKAIST/main/assets/42648067/bf243f1a-5af2-4728-b01b-e47e28bd29d5)

## 기타 여러 사용법
https://bigdata-doctrine.tistory.com/17 여기에 잘 나와 있네요~ 참고해서 짜면 좋을거같아요

