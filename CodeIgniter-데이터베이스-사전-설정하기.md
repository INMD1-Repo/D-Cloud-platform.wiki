 서론
우리가 데이터베이스에 사용하기 전에 테이블이나 데이터타입을 사전에 설정을 해줘야하는데 이괴정을 한번 해보자

## 마이그레이션(Migration) 사용
CodeIgniter의 마이그레이션 기능을 사용하여 테이블을 생성할 수 있다.

```bash
php spark make:migration create_users_table
```

## App/Database/Migrations에 생성된 파일 구성하기
위 명령어를 구성하기 마이그레이션 폴더에 파일이 구성되는데 아래에 방법을 코드를 이용해서 우리가 사용할 구조를 정의한다.

```php
public function up()
{
    $this->forge->addField([
        'id' => [
            'type'           => 'INT',
            'constraint'     => 5, -> 크기제한
            'unsigned'       => true,
            'auto_increment' => true,
        ],
        'username' => [
            'type'       => 'VARCHAR',
            'constraint' => '100', -> 크기제한
        ],
        'email' => [
                'type'       => 'VARCHAR',
                'constraint' => '100', -> 크기제한
        ]
        // 다른 필드들...
    ]);
    $this->forge->addKey('id', true);
    $this->forge->createTable('users');
}
```
아니면 직접 SQL문법을 이용해서 실행할수 있다.
```php
$db = \Config\Database::connect();
$db->query("CREATE TABLE users (
    id INT(5) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(100) NOT NULL,
    email VARCHAR(100) NOT NULL
)");
```
## 데이터베이스 설정적용
```
php spark migrate
```
위 명령어로 데이터베이스에 설정을 적용한다.

## 예시
나는 로그인기능을 구현할것이기 때문에 아래에 코드를 사용했다.
```php
<?php

namespace App\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateUsersTable extends Migration
{
    public function up()
    {
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'constraint'     => 5,
                'unsigned'       => true,
                'auto_increment' => true,
            ],
            'email' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
                'unique'     => true,
            ],
            'name' => [
                'type'       => 'VARCHAR',
                'constraint' => '100',
            ],
            'phone_number' => [
                'type'       => 'VARCHAR',
                'constraint' => '20',
            ],
            'student_id' => [
                'type'       => 'VARCHAR',
                'constraint' => '20',
                'unique'     => true,
            ],
            'username' => [
                'type'       => 'VARCHAR',
                'constraint' => '50',
                'unique'     => true,
            ],
            'password' => [
                'type'       => 'VARCHAR',
                'constraint' => '255',
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);

        $this->forge->addKey('id', true);
        $this->forge->createTable('users');
    }

    public function down()
    {
        $this->forge->dropTable('users');
    }
}
```
## 참조
http://ci4doc.cikorea.net/database/configuration.html