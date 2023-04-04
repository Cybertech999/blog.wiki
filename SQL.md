## HIVE 쿼리 - 행을 열로 변환(피벗팅), 문자형을 숫자형으로 변환

select a.*, b.model_year, b.series_name, b.trim_name, b.hmc_model_cd from
(select vin, 
    sum(case when month = 1 then cast(replace(data, ',' ,'') as float) end) as december,
    sum(case when month = 2 then cast(replace(data, ',' ,'') as float) end) as January,
    sum(case when month = 3 then cast(replace(data, ',' ,'') as float) end) as February
from vcrm_test.vcrm_inv_usage_2023q1
group by vin) a left outer join hma_cva.v_vehicle b
on a.vin = b.vin