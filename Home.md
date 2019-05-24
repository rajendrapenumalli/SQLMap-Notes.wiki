### SQL Injection:

### Installing SQL-map on ubuntu:

### SQL Injection with:	

```

* Enumerating databases:                    sqlmap -u <url> --dbs
* HTTP request:			            sqlmap -u <url>
* HTTP Request +Cookie+For all DB's         sqlmap -u <url> --cookie='<cookie>'  -v 5	
* Http Request+ Cookie+ For Known DB Type   sqlmap -u <url> --cookie='<cookie>'  --dbms=oracle  -v 3
* http req+Cookie+Known DB +Just REST Request traffic 	sqlmap -u <url> --cookie='<cookie>'  --dbms=oracle  -v ```