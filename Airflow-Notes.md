Workflows are call DAGs (Directed Acyclic Graph). A DAG is __a collection of all the tasks you want to run, organized in a way that reflects their relationships and dependencies__.   

Operators:  
- Sensors: Sensors will keep running until a certain criteria is met (e.g. a certain time, external file, or upstream data source)    
- Operators: Operators trigger a certain action (e.g. run a bash command, execute a python function, etc.)    
- Transfers: This moves data from one location to another (e.g. move data from MySql to Hive)    