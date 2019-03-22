# MIMIC-OMOP 빌드 전 준비 사항

1. [MIMIC DB 적재](https://github.com/ABMI/MIMIC-III/wiki/PostgreSQL-Server%EB%A1%9C-MIMIC-III-DB-%EC%A0%81%EC%9E%AC)
2. [Athena Vocabulary 폴더](https://github.com/OHDSI/Vocab-download)

<b>이전의 작업 경로(MIMIC DB 폴더, MIT-LCP mimic-omop 폴더가 있는 폴더)에서 시작합니다.</b>

### 0. MIMIC-OMOP 폴더 및 CDM 폴더 가져오기

```
git clone https://github.com/MIT-LCP/mimic-omop.git
cd mimic-omop
```

위의 git clone한 폴더가 이번 페이지 작업의 기본 위치가 됩니다.

```
git clone https://github.com/OHDSI/CommonDataModel.git
cd CommonDataModel
git reset --hard 0ac0f4bd56c7372dcd3417461a91f17a6b118901
cd ..
cp CommonDataModel/PostgreSQL/*.txt omop/build-omop/postgresql/
sed -i 's/^CREATE TABLE \([a-z_]*\)/CREATE UNLOGGED TABLE \1/' "omop/build-omop/postgresql/OMOP CDM postgresql ddl.txt"
```
reset을 하는 이유는 특정 커밋으로 고정하여 DDL 파일이 항상 동일한 작업을 실행할 수 있도록 합니다.

### 1. 'omop' SCHEMA 생성 및 코멘트 추가

원문의 export는 CMD에서 사용할 수 없었기에 다음과 같이 작업하였습니다.

```
psql -U <유저명> -d <데이터베이스 이름> -h <서버 주소> -c "DROP SCHEMA IF EXISTS <스키마 이름> CASCADE;"
psql -U <유저명> -d <데이터베이스 이름> -h <서버 주소> -c "CREATE SCHEMA <스키마 이름>;"
psql -U <유저명> -d <데이터베이스 이름> -h <서버 주소> -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/OMOP CDM postgresql ddl.txt"
```
> 스키마를 지정한 경우 Windows10 pgAdmin4 에서는 스키마에 정렬된 것으로 나오지만 MAC에서는 <스키마명>.<테이블명>으로 구성되어 있으므로 public 스키마를 이용하여 작업하거나 ETL 후 public으로 스키마 이동이 가능함

```
psql -U <유저명> -d <데이터베이스 이름> -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/mimic-omop-alter.sql"
psql -U <유저명> -d <데이터베이스 이름> -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/omop_cdm_comments.sql"
```
> 테이블 내 컬럼을 추가하거나 컬럼의 타입을 변경하고 코멘트를 추가함

### 2. Athena Vocabulary 적재

> Athena Vocabulary 홈페이지에서 받았을 경우 cpt4를 실행하게 되어있음.

```
mklink /d extras/athena <Athena Vocabulary 폴더 경로>
```
심볼릭 링크를 지정하지 않으면 이후 extras/athena를 사용하는 코드가 나올 때 마다 수정하여야 합니다.
심볼릭 링크가 Permission 문제로 되지 않는다면 cmd를 관리자 권한으로 실행시켜주세요.

```
psql -U <유저명> -d <데이터베이스 이름> -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/omop_vocab_load.sql"
```
> 위의 명령어를 실행했을 때 Encoding 문제로 적재되지 않는 이슈가 있으며 이는 sql 파일에서 에러가 나는 구간을 찾아 '... CSV HEADER Encoding 'UTF-8' ...' 으로 수정해주면 적재됨.

> PGadmin4에서 import 실행 시 Header Yes, Delimiter [tab] 으로 실행하면 적재는 되나 모든 레코드가 올라간 것이 아니므로 전체 레코드 수를 꼭 확인해야함.