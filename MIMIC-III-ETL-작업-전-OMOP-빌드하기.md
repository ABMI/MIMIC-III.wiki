# MIMIC-OMOP 빌드 전 준비 사항

1. [MIMIC DB 적재](https://github.com/ABMI/MIMIC-III/wiki/PostgreSQL-Server%EB%A1%9C-MIMIC-III-DB-%EC%A0%81%EC%9E%AC)
2. [Athena Vocabulary 폴더](https://github.com/OHDSI/Vocab-download)

# MIMIC-OMOP 빌드 과정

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

### 1. 'omop' SCHEMA 생성하기

원문의 export는 CMD에서 사용할 수 없었기에 다음과 같이 작업하였습니다.

```
psql -U postgres -d mimic -c "DROP SCHEMA IF EXISTS <스키마 이름> CASCADE;"
psql -U postgres -d mimic -c "CREATE SCHEMA <스키마 이름>"
psql -U postgres -d mimic -c "SET search_path TO <스키마 이름>;" -f "omop/build-omop/postgresql/OMOP CDM postgresql ddl.txt"
```
> 스키마를 지정한 경우 Windows10 pgAdmin4 에서는 스키마에 정렬된 것으로 나오지만 MAC에서는 <스키마명>.<테이블명>으로 구성되어 있으므로 public 스키마를 이용하여 작업하거나 ETL 후 public으로 스키마 이동이 가능함

### 2. 