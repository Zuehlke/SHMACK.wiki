# 00 Install Zeppelin
# Update Zeppelin Label
 
[[https://github.com/username/repository/blob/master/img/octocat.png|alt=octocat]]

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