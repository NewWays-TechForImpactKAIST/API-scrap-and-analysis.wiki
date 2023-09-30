
# data.go.kr API 사용법 
API키
  * 발급 : [중앙선거관리위원회 후보자 정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000908) 등 해당 API 사이트에서 활용신청 > 로그인 (아이디 없으면 회원가입) > 발급사유 등 입력 > Encode, Decode키 중 Decode키 사용
  * 코드에서 사용 : /mykey.py에다 다음과 같이 쓴다 : `serviceKey = '(키)'`

상세 (코드 등)
* 예비후보자, 후보자 데이터 API path (출처: [후보자정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000908) > 참고문서)

  * `getPoelpcddRegistSttusInfoInqire`가 후보자 데이터를 가져오는 API이며, 후보자 등록이 개시되면 예비후보자 정보 조회는 막는다.

* 선거종류코드 (출처: [코드정보](https://www.data.go.kr/tcs/dss/selectApiDataDetailView.do?publicDataPk=15000897) > 참고문서)

  * (0) 대표선거명, (1)대통령, (2)국회의원, (3)시도지사, (4)구시군장, (5)시도의원
  * **(6)구시군의회의원**, (7)국회의원비례대표, (8)광역의원비례대표, **(9)기초의원비례대표**, (10)교육의원, (11)교육감

* 최근선거날짜
  * 국회의원(sgTypecode = 2): `parliamentVote = [20200415, 20220309, 20220601, 20230405]`
  * 구시군의회의원(sgTypecode = 6): `parliamentVote = [20220601, 20230405]`

* [기타 여러 사용법](https://bigdata-doctrine.tistory.com/17)

