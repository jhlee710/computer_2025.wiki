# 실습 과정

***

## 1. sqlite3.exe 실행

***

Connected to a transient in-memory database.이 있는지 확인 완료.
<img width="1104" height="622" alt="스크린샷 2025-12-07 012831" src="https://github.com/user-attachments/assets/62cfe487-e64c-4b2b-9f34-2fd7463235f6" />

***


## 2. 테이블 생성 및 확인

***

<img width="1106" height="624" alt="스크린샷 2025-12-07 012850" src="https://github.com/user-attachments/assets/98038690-23a5-4f42-9dee-2c731738a095" />

***

## 3. 데이터 삽입 후 확인

***

<img width="1102" height="621" alt="스크린샷 2025-12-07 012911" src="https://github.com/user-attachments/assets/ebbe5ab4-b454-49c9-86f5-cc666c835704" />

***

## 4. 중복 키 오류 확인

***

<img width="1107" height="620" alt="스크린샷 2025-12-07 012934" src="https://github.com/user-attachments/assets/230b75e3-5b87-49d0-938f-f279c2656dca" />

***

## 5. 추가 레코드 삽입 후 전체 데이터 조회

***

<img width="1102" height="626" alt="스크린샷 2025-12-07 013001" src="https://github.com/user-attachments/assets/846bbfc8-050a-450d-ac9f-b3f3eb25c632" />

***

## 6. 데이터베이스 파일 저장 및 불러오기

***

<img width="1109" height="615" alt="스크린샷 2025-12-07 013925" src="https://github.com/user-attachments/assets/599f89a3-9711-456a-bc1d-b3e8ea167971" />

***

# 실습 소감

***

## SQLite 사용 후

***

SQLite를 사용해 SQL 명령어를 직접 실행해 보면서 테이블 생성, 데이터 삽입, 수정, 조회 등이 어떤 순서로 이루어지는지 구체적으로 확인할 수 있었다. 각 명령어가 실제 데이터 구조에 어떤 변화를 주는지 직접 확인하면서 데이터베이스의 기본 동작 원리—스키마 정의, 데이터 저장 방식, 조건 기반 검색 처리—를 이해하는 데 도움이 되었다. 또한 서버 없이 동작하는 SQLite의 특성을 통해 데이터베이스가 내부적으로 파일 형태로 데이터를 관리한다는 점도 명확히 알 수 있었다.