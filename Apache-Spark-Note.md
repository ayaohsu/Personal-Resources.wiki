### Spark Basics
What is Spark? Spark is a fast and general engine for large-scale data processing.  

Driver Program (Spark Context) --> Cluster Manager (Spark, YARN) --> multiple executors (cache and tasks)  

DAG engine to optimize workflows so it is very fast ("100 times faster than MapReduce")   

Built around one main concept: Resilient Distributed Dataset  

**Lazy evaluation**: Nothing actually happens in your driver program until an action is called!  
(Actions: collect, count, reduce, etc.)  