# DDL

## CREATE

```sql
#데이터 베이스 생성 명령어
CREATE DATABASE 데이터베이스명
CREATE DATABASE bookdata;

#데이터베이스 생성 및 속성 설정 명령어
CREATE DATABASE 데이터베이스명 CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

#테이블 생성 명령어
CREATE TABLE 테이블명 (id INT PRIMARY KEY AUTO_INCREMENT,
											name VARCHAR(30) NOT NULL,
											address VARCHAR(100) NOT NULL); 
```

- varchar와 char의 차이
    - char : 고정길이 문자열 타입. 만약 타입 만큼의 데이터가 들어오지 않는 경우 이후의 공간을 스페이스로 채움.  헤더에 레코드 길이 정보 없음.
    - varchar : 가변길이 문자열 타입으로 크기 만큼의 데이터가 들어오지 않아더라도 이후의 공간을 스페이스로 채우지 않음. 헤더에 레코드 길이 정보가 포함.

## DROP

테이블을 삭제하거나 데이터베이스를 삭제하는 명령어 

```sql
#데이터 베이스 삭제 
DROP DATABASE 데이터베이스명;
DROP DATABASE bookdata;

#테이블 삭제
DROP TABLE 테이블명; 
DROP TABLE users; 
```

## ALTER

테이블의 내용을 수정할 수 있는 명령어 

```sql
# 테이블 컬럼 추가
ALTER TABLE 테이블명 ADD COLUMN 컬럼명 데이터타입;
ALTER TABLE users ADD COLUMN name varchar(32) NOT NULL;

#테이블 컬럼 데이터타입 변경
ALTER TABLE 테이블명 MODIFY COLUMN 컬럼명 데이터타입;
ALTER TABLE users MODIFY COLUMN age INT NULL;

#테이블 컬럼명 변경 
ALTER TABLE 테이블명 CHANGE COLUMN 바꾸기전 컬럼명 새로운 컬럼명 새로운 데이터타입;
ALTER TABLE users CHANGE COLUMN gen gender varchar(16) NULL;

#테이블 컬럼 삭제 
ALTER TABLE 테이블명 DROP COLUMN 컬럼명;
ALTER TABLE users DROP COLUMN home_number;

#테이블 이름 변경
ALTER TABLE 바꾸기전 테이블명 RENAME 새로운 테이블명;
ALTER TABLE users RENAME players;

#테이블에 PRIMARY KEY 만들기 
ALTER TABLE 테이블명 ADD PRIMARY KEY (컬럼명);
ALTER TABLE test ADD PRIMARY KEY (name);

#테이블에 PRIMARY KEY 삭제하기
ALTER TABLE 테이블명 DROP PRIMARY KEY;
ALTER TABLE players DROP PRIMARY KEY; 

```

## RENAME

테이블 이름 변경하는 명령어 

```sql
RENAME TABLE 바꾸기전 테이블 명 TO 새로운 테이블 명;
RENAME TABLE test To testTable;
```


## TRUNCATE

테이블 안의 데이터를 삭제하는 명령어

```sql
TRUNCATE TABLE 테이블명;
TRUNCATE TABLE testTable; 
```


# DML

## SELECT

행 검색 

```sql
SELECT * FROM 테이블명;
SELECT * FROM test;
```

## UPDATE

행 수정

```sql
UPDATE 테이블명 SET 컬럼명 = 값 WHERE 컬럼명 = 값 (조건) 
UPDATE users SET email = 'hong@naver.com' WHERE id = 1;
```

where 없이 실행하면 다 바뀜 


## INSERT

행 등록

```sql
INSERT INTO 테이블명 (컬럼명, 컬럼명) VALUES(넣을 값, 넣을 값); 
INSERT INTO testTabel (id, name) VALUES(1, "HONG");
```

## DELETE

행 삭제 

```sql
DELETE FROM  테이블 명 WHERE 컬럼명 = 값
DELETE FROM user WHERE id = 1
```

where 없이 실행하면 다 지워짐 


## GRANT

사용자 권한을 설정하는 명령어

```sql
#사용자 권한 부여 명령어 
GRANT 권한종류 ON 대상 TO 계정명 IDENTIFIED BY 암호 [WITH GRANT OPTION]; 

#모든 권한을 가진 계정 생성 
GRANT ALL ON *.* TO test@localhost IDENTIFIED BY "test1";

#특정 데이터베이스에 조회권한을 가진 계정 생성 
GRANT SELECT ON test.* TO test@localhost IDENTIFIED BY "test1"; 

#GRANT로 계정생성 후 아래의 명령어를 실행해야 적용됩니다. 
FLUSH privileges;
```

## REVOKE

권한 해제하는 명령어

```sql
#권한 해제 명령어 
REVOKE insert, update, create ON [DB명.테이블명] TO [user@host]; 

#전체 권한 해제 명령어 
REVOKE ALL ON [DB명.테이블명] TO [user@host];

```

## COMMIT

작업한 결과를 물리적 디스크로 저장하고 이전까지의 작업을 저장하는 명령어

```sql
COMMIT;
```

## ROLLBACK

작업했던 내용을 원래의 상태로 복구하기 위한 명령어

```sql
ROLLBACK;
```
