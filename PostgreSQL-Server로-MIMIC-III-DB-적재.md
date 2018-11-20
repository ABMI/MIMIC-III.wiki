

# 적재 전 준비
1. MIMIC DB 데이터 (v 1.4 기준으로 작성되었음)
2. PostgreSQL v 9.6 ~
3. MIT-LCP mimic-omop 폴더 (참조 : https://github.com/MIT-LCP/mimic-omop/blob/master/omop/build-omop/postgresql/README.md)
* Windows 10에서 진행되었습니다
# 적재 과정
### 1. MIMIC DB 폴더, MIT-LCP mimic-omop 폴더가 위치한 폴더에서 시작 

PostgreSQL 서버에 적재하고자 한다면 다음과 같이 로그인

```psql -U <로그인 아이디> -h <서버 IP>```

로컬 서버에 올린다면 아이디만 입력합니다.

### 2. 서버에 DATABASE 생성을 위해 다음과 같이 입력

```
DROP DATABASE IF EXIST <데이터베이스 이름>;
CREATE DATABASE <데이터베이스 이름> OWNER <유저명>;
```

### 3. 생성한 DATABASE에 접속하기 위해 다음과 같이 입력

```
\c <생성한 데이터베이스 이름>
```

### 4. 생성한 DATABASE에 SCHEMA를 생성하기 위해 다음과 같이 입력

```
CREATE SCHEMA <스키마 이름>
```

### 5. 생성한 스키마를 쿼리가 적용될 스키마로 지정

```
\set search_path to <생성한 스키마 이름>
```

### 6. 생성한 스키마에 다음의 쿼리 파일을 적용

```
\i <파일의 위치>/postgres_create_tables.sql
```

이 쿼리는 생성한 스키마에 빈 table을 생성합니다. 1번 과정을 따라 작업하였다면 실제 명령어는 다음과 같습니다.

```
\i mimic-omop/mimic/build-mimic/postgres_create_tables.sql
```

> 원문 : https://mimic.physionet.org/tutorials/install-mimic-locally-windows/