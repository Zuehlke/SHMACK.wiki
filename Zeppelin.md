# 00 Install Zeppelin
## Update Zeppelin Label
Go to "Services" and click on "marathon" - a taskbar opens and there click on "Open Service" (blue button). Afterwards select Zeppelin and click on the "Configuration" tab. On the right hand side click on "edit". 

> HAPROXY_GROUP : external

> HAPROXY_0_PORT : 8083

## Update Marathon Label

> HAPROXY_GROUP : external

> HAPROXY_0_PORT : 8082

# 00 Opening Zeppelin
> open-shmack-zeppelin.sh

# 01 First step
## Loading file
Simply, use "wget" in order to load any file into Zeppelin using Spark, e.g.

> %sh  
> wget https://s3.amazonaws.com/apache-zeppelin/tutorial/bank/bank.csv

## Execute shell commandos
Shell commandos can be executed using the %sh formula, e.g.

> %sh  
> ls -l  
> mv bank-full.csv bank-full2.csv  
> rm bank-full.csv  

# 02 Data retrieval