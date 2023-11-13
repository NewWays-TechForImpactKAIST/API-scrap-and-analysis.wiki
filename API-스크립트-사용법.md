## API 스크립트 사용법
### 당선자 API
`usage: python -m API.elected [-h] [--drop-columns DROP_COLUMNS] [--save-method {excel,mongo}] sgTypecode sgIds`

#### Positional arguments
- `sgTypecode`:  선거타입 입력 (단일 입력)
- `sgIds`: 선거ID 입력 (복수 입력 가능, 콤마로 구분)

#### Options
- `--drop-columns DROP_COLUMNS`: 결과로부터 제거할 열 이름 (복수 입력 가능, 콤마로 구분)
    - 기본값: `"num,huboid,hanjaName,giho,gihoSangse,dugsu,dugyul"` -> 결과순서, 후보자ID, 한자성명, 기호, 기호상세, 득표수, 득표율 정보를 제거
- `--save-method {excel, mongo}`: 데이터 저장 방식 지정 (`excel`, `mongo` 중 선택)
    - 기본값: `excel`
    - MongoDB에 저장 시 다음과 같은 형태로 각 엔트리마다 업데이트
    ```python
    main_collection.update_one(
        {
            "council_id": district_id,
            "council_type": SG_TYPECODE_TYPE[sgTypecode],
        },
        {"$push": {"councilors": entry}},
        upsert=True,
    )
    ```

### 후보자 API
`usage: python -m API.candidate [-h] [--drop-columns DROP_COLUMNS] [--save-method {excel,mongo}] sgTypecode sgIds`

당선자 API와 동일 (다른 부분만 기재)

#### Options
- `--drop-columns DROP_COLUMNS`: 결과로부터 제거할 열 이름 (복수 입력 가능, 콤마로 구분)
    - 기본값: `"num,huboid,hanjaName,regdate,status"` -> 결과순서, 후보자ID, 한자성명, 등록일, 등록상태 정보를 제거
- `--save-method {excel}`: 데이터 저장 방식 지정
    - 후보자 API의경우 현재 엑셀 저장만 가능하도록 구현