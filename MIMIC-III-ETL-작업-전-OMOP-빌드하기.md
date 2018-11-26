# MIMIC-OMOP 빌드 전 준비 사항

1. [MIMIC DB 적재](https://github.com/ABMI/MIMIC-III/wiki/PostgreSQL-Server%EB%A1%9C-MIMIC-III-DB-%EC%A0%81%EC%9E%AC)
2. [Athena Vocabulary 폴더](https://github.com/OHDSI/Vocab-download)

# MIMIC-OMOP 빌드 과정

> mimic-omop 폴더에서 시작

### 0. MIMIC-OMOP 폴더 및 CDM 폴더 가져오기

```
git clone https://github.com/MIT-LCP/mimic-omop.git
cd mimic-omop
```

위의 git clone한 폴더가 기본 위치가 됩니다.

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
psql -U postgres -d mimic -c "DROP SCHEMA IF EXISTS <스키마 이름> CASCADE;"
psql -U postgres -d mimic -c "CREATE SCHEMA <스키마 이름>;"
psql -U postgres -d mimic -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/OMOP CDM postgresql ddl.txt"
```
> 스키마를 지정한 경우 Windows10 pgAdmin4 에서는 스키마에 정렬된 것으로 나오지만 MAC에서는 <스키마명>.<테이블명>으로 구성되어 있으므로 public 스키마를 이용하여 작업하거나 ETL 후 public으로 스키마 이동이 가능함

```
psql -U postgres -d mimic -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/mimic-omop-alter.sql"
psql -U postgres -d mimic -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/omop_cdm_comments.sql"
```
> 테이블 내 컬럼을 추가하거나 컬럼의 타입을 변경하고 코멘트를 추가함

### 2. Athena Vocabulary 적재

> Athena Vocabulary 홈페이지에서 받았을 경우 cpt4를 실행하게 되어있음.

```
mklink <Athena Vocabulary 폴더 경로> extras/athena
```
이후 실행할 쿼리문에서 경로가 심볼릭 링크로 지정되어 있기 때문에 설정해주었으나 omop_vocab_load.sql에서 csv의 위치를 수정하면 심볼릭 링크를 사용할 필요는 없습니다.
```
psql -U postgres -d mimic -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/omop_vocab_load.sql"
```
> 위의 명령어를 실행했을 때 Encoding 문제로 적재되지 않는 이슈가 있으며 이는 iconv 혹은 PGadmin4에서 import로 해결할 수 있음.

> PGadmin4에서 import 실행 시 Header Yes, Delimiter [tab] 으로 실행하면 적재됨.