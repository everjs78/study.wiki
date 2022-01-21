# Table drop 후 다시 생성
이미 생성된 table에서 DDL 얻기
```
SELECT t.ddl
FROM `hyperlounge-dev.dashboard.INFORMATION_SCHEMA.TABLES` t
WHERE t.table_name = 'convert_job_history_v2'
```
				
 