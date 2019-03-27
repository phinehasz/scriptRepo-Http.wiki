**mysql:**  
查看正在执行的sql  
` select * from information_schema.processlist where COMMAND != "Sleep" ORDER BY time desc;`