Q circular import error in `requests.py`

A `python3 scrap/utils/spreadsheet.py` 말고 `python3 -m scrap.utils.spreadsheet` 로 실행하기. 모듈을 다 패키지화했기 때문.

***

Q localhost 가 연결을 거부 (구글 인증 시)

A 리모트 서버에서 코드를 돌릴 때 발생. 브라우저의 포트넘버(예:41235) 확인한 후 `ssh -L 8080:localhost:41235 myname@example.com`. 서버측 포트로 url이 전달됐기 때문에, 로컬로 옮겨 와야 한다. 이후 브라우저 주소창의 41235를 8080로 변경하면 인증완료. 

***

Q matplotlib의 글꼴 깨짐 문제

A https://jinyes-tistory.tistory.com/70 참고해서 해결하기.

내 컴퓨터에서 바뀐 점:
- 코드에서 NanumSquareL을 쓰다 보니 #font.family:  NanumSquare로 바꾸고 ttf폴더에 NanumSquareL.ttf 넣기
- fontList.json이 아닌 fontList-v330.json