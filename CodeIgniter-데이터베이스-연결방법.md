## 관리자에게 원격 DB받기
1. @INMD에게 .env파일을 요청한다.
2. 받은 파일을 폴더 루트에 .env을 넣는다
3. php spark serve을 해서 http://localhost:8080/test-db에 들어가서 DB가 정상적으로 연결되었는지확인한다.

## 개인 데이터베이스 이용하기
1. https://github.com/codeigniter4/CodeIgniter4/blob/develop/env 파일을 복사한다.
2. env파일을 .env로 바꾼다
3. .env안에 Database.default.*** 의 행의 주석을 제거한다.
```
#--------------------------------------------------------------------
# DATABASE
#--------------------------------------------------------------------

# database.default.hostname = localhost
# database.default.database = ci4
# database.default.username = root
# database.default.password = root
# database.default.DBDriver = MySQLi
# database.default.DBPrefix =
# database.default.port = 3306

-> 아래 행 부분은 주석 풀 필요가 없다.
# If you use MySQLi as tests, first update the values of Config\Database::$tests.
# database.tests.hostname = localhost
# database.tests.database = ci4_test
# database.tests.username = root
# database.tests.password = root
# database.tests.DBDriver = MySQLi
# database.tests.DBPrefix =
# database.tests.charset = utf8mb4
# database.tests.DBCollat = utf8mb4_general_ci
# database.tests.port = 3306
```
4. 거기에 에디터를 넣는다.
5. php spark serve을 해서 http://localhost:8080/test-db에 들어가서 DB가 정상적으로 연결되었는지확인한다.