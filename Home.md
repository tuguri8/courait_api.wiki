# CourAIt-Server

### 상위 카테고리

| 카테고리      | DB내 카테고리 이름 |
| ------------- | ------------------ |
| 패션          | fashion            |
| 화장품/미용   | cosmetic           |
| 디지털/가전   | digital            |
| 가구/인테리어 | interior           |
| 출산/육아     | kid                |
| 식품          | food               |
| 스포츠/레저   | sports             |
| 생활/건강     | life               |
| 여행/문화     | culture            |

### 식품 하위 카테고리

| 카테고리          | DB내 카테고리 이름 |
| ----------------- | ------------------ |
| 축산              | meat               |
| 수산              | fish               |
| 농산물            | agriculture        |
| 반찬              | banchan            |
| 김치              | kimchi             |
| 과자              | snack              |
| 음료              | beverage           |
| 아이스크림        | icecream           |
| 냉동/간편조리식품 | frozen             |
| 가공식품          | gagong             |
| 건강식품          | health             |



### API

#### history

- **[월 단위 지출 내역 조회](./월-단위-지출-내역-조회)**

  ```
  [GET] /history/month?year={year}&month={month} (+x-access-token)
  ```

- **[일 단위 지출 내역 조회](./일-단위-지출-내역-조회)**

  ```
  [GET] /history/day?year={year}&month={month}&day={day}
  (+x-access-token)
  ```

- **[전월 대비 지출 조회](./전월-대비-지출-조회)**

  ```
  [GET] /history/prev?month={month} (+x-access-token)
  ```

- **[분류별 지출 금액, 내역 조회](./분류별-지출-금액,-내역-조회)**

  ```
  [GET] /history/category?category={category} (+x-access-token)
  ```

- **[분류별 지출 점유율 조회](./분류별-지출-점유율-조회)**

  ```
  [GET] /history/percent (+x-access-token)
  ```

- **[월 단위 지출 내역 엑셀 파일 제공](./월-단위-지출-내역-엑셀-파일-제공)**

  ```
  [GET] /history/excel (+x-access-token)
  ```

- **[예산 대비 지출 조회](./예산-대비-지출-조회)**

  ```
  [GET] /history/budget (+x-access-token)
  ```

- **[사용자 지출 수동 입력](./사용자-지출-수동-입력)**

  ```
  [POST] /history/new (+x-access-token)
  ```

- **[지출 내역 엑셀로 내보내기](./지출-내역-엑셀로-내보내기)**

  ```
  [GET] /history/excel (+x-access-token)
  ```

- **[지출 내역 엑셀로 내보내기(모바일)](./지출-내역-엑셀로-내보내기(모바일))**

  ```
  [GET] /history/excelmobile (+x-access-token)
  ```

#### user

- **[사용자 설정 예산 조회](./사용자-설정-예산-조회)**

  ```
  [GET] /user/budget (+x-access-token)
  ```

- **[사용자 문의하기 입력](./사용자-문의하기-입력)**

  ```
  [POST] /user/feedback (+x-access-token)
  ```

- **[사용자 로그아웃](./사용자-로그아웃)**

  ```
  [POST] /user/logout (+x-access-token)
  ```

- **[사용자 예산 설정](./사용자-예산-설정)**

  ```
  [PUT] /user/budget (+x-access-token)
  ```

- **[사용자 탈퇴](./사용자-탈퇴)**

  ```
  [DELETE] /user/withdrawl (+x-access-token)
  ```

#### auth

- **[사용자 로그인](./사용자-로그인)**

  ```
  [POST] /auth/login
  ```

- **[사용자 회원가입](./사용자-회원가입)**

  ```
  [POST] /auth/reg
  ```

- **[사용자 아이디 찾기](./사용자-아이디-찾기)**

  ```
  [POST] /auth/search/id
  ```

- **[사용자 비밀번호 찾기](./사용자-비밀번호-찾기)**

  ```
  [POST] /auth/search/pw
  ```

#### admin

- **[회원 정보 조회](./)**

  ```
  [GET] /admin/user/info
  ```

- **[문의하기 내용 조회](./)**

  ```
  [GET] /admin/feedback
  ```

- **[회원 지출 내역 조회](./)**

  ```
  [GET] /admin/history?phone={phone}
  ```

- **[관리자 로그인](./)**

  ```
  [POST] /admin/login
  ```

- **[관리자 로그아웃](./)**

  ```
  [POST] /admin/logout
  ```

- **[관리자 등록](./)**

  ```
  [POST] /admin/new
  ```

- **[사용자에게 매일 보내기](./)**

  ```
  [POST] /admin/mail
  ```

- **[사용자 계정 삭제](./)**

  ```
  [POST] /admin/user/info
  ```

