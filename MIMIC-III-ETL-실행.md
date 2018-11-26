### 0. MIMIC III ETL 전 준비 사항
1. [MIMIC DB 적재](https://github.com/ABMI/MIMIC-III/wiki/PostgreSQL-Server%EB%A1%9C-MIMIC-III-DB-%EC%A0%81%EC%9E%AC)
2. [MIMIC-OMOP 생성](https://github.com/ABMI/MIMIC-III/wiki/MIMIC-III-ETL-%EC%9E%91%EC%97%85-%EC%A0%84-OMOP-%EB%B9%8C%EB%93%9C%ED%95%98%EA%B8%B0)
3. CMD에서 Rscript 실행 (R 환경 변수 설정 필요)
### 1. mimic_id 생성하기
```
psql -U <유저 아이디> -d <DB 이름> -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/postgres_create_mimic_id.sql"
```
위 명령어로 mimic_id를 추가해줄 수 있습니다.
생성하는데 걸리는 작업 시간을 알고 싶다면 다음 명령어를 사용하면 됩니다.
```
psql -U <유저 아이디> -d <DB 이름> -c "SET search_path TO <스키마 이름>;" -f "etl/etl_sequence.sql"
```
> 두 명령어의 차이는 timing의 유무이므로 어떤 것으로 실행하든 결과는 동일.
### 2. ETL 실행 전 매핑
Rscript의 코드를 실행하여 매핑을 진행하므로 다음 'mimic-omop.cfg'파일이 생성해줍니다
```
host = <서버 아이피>

dbname = <DB 이름>

port = <포트 번호>

user = <유저 아이디>

password = <유저 비밀번호>
```
그 후 다음 명령어를 실행합니다.
```
Rscript etl/ConceptTables/loadTables.R <스키마 이름>
```
### 3. ETL 실행

다음의 코드를 실행합니다.
```
psql -U <유저 아이디> -d <DB 이름> -h <서버 아이피> -c "SET search_path TO <스키마 이름>;" -f "etl/etl.sql"
```
> 현재 etl.sql에 :OMOP_SCHEMA를 사용하여 매뉴얼 수정 필요..