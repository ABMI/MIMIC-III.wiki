

# 적재 전 준비
1. MIMIC DB 데이터 (v 1.3 기준으로 작성되었음)
2. PostgreSQL v 9.6 ~
3. [MIT-LCP mimic-omop 폴더](https://github.com/MIT-LCP/mimic-omop)
* Windows 10에서 진행되었습니다
# 적재 과정
### 1. MIMIC DB 폴더, MIT-LCP mimic-omop 폴더가 있는 폴더에서 시작 

PostgreSQL 서버에 적재하고자 한다면 다음과 같이 로그인

```
psql -U <로그인 아이디> -h <서버 IP>
```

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

### 7. Import MIMIC-3 DATA

데이터를 적재하기 전에 두 가지 파일에 문제가 있어 실행 중 에러로 Rollback 됩니다.
동일한 데이터일 경우에는 다음과 같은 방법으로 에러를 제거할 수 있습니다.

1. Admissions - Row_id 8031 에서 DIAGNOSIS 컬럼의 내용 PNEUMONIA 끝에 '을 제거
2. D_items-> Row_id 786 에서 Label 컬럼의 내용 NICARDIPINE MCQ/KG/ 끝에 '을 제거

그 후 다음의 커맨드를 입력하면 데이터가 적재됩니다.
```
\i mimic-omop/mimic/build-mimic/postgres_load_data.sql
```

PGADMIN4를 이용하여 import할 경우 특정 데이터가 올라가지 않는 경우가 있고 그 경우 해결책은 다음과 같다.

inputevents_cv, noteevents , Chartevents -> 파일 사이즈로 인해서 pgadmin4에선 import 할 수 없음. psql에서 copy를 이용한 작업을 권장.

> 원문 : https://mimic.physionet.org/tutorials/install-mimic-locally-windows/