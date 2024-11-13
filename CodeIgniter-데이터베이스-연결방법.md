## 관리자에게 원격 DB받기
1. @INMD에게 .env파일을 요청한다.
2. 받은 파일을 폴더 루트에 .env을 넣는다
3. php spark serve을 해서 http://localhost:8080/test-db에 들어가서 DB가 정상적으로 연결되었는지확인한다.

## 개인 데이터베이스 이용하기
1. https://github.com/codeigniter4/CodeIgniter4/blob/develop/env 파일을 복사한다.
2. env파일을 .env로 바꾼다
3. .env안에 Database.default.*** 의 행의 주석을 제거한다.
4. 거기에 에디터를 넣는다.
5. php spark serve을 해서 http://localhost:8080/test-db에 들어가서 DB가 정상적으로 연결되었는지확인한다.