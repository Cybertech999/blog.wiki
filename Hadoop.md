## HIVE data extraction in CLI
* HUE로는 100,000건 이상의 레코드 로컬로 다운로드 불가  --> CLI에서 작업 필요 (HIVE CLI 접속은 SSH로 게이트웨이서버로 접속)
* 명령어1: 동작하기는 하나, csv 파일 포맷으로 깔끔하게 떨어지지 않음 ('|'를 구분자로 깔끔하게 만드는 작업 필요)  
hive -e 'select * from your_Table' | sed 's/[\t]/,/g'  > /home/yourfile.csv  
* 명령어2: 시도해보진 않았음 (참고: https://stackoverflow.com/questions/63027356/export-hql-output-to-csv-in-beeline)  
INSERT OVERWRITE LOCAL DIRECTORY '/home/lvermeer/temp'  
ROW FORMAT DELIMITED  
FIELDS TERMINATED BY ','  
select * from table;  

