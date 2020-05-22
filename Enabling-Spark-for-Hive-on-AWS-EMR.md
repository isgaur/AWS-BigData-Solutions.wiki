HIVE ON SPARK

 

In EMR as of now we use two execution engines for Hive: Mapreduce (mr) and TEZ,  whereas hive can utilize Spark as its execution engine. Below steps will guide you how to enable Spark execution engine for Hive on EMR cluster:

 

EMR Version Used: 5.26.0 (also tested with EMR 5.24.1, 5.17.0)

Applications Used: Hive and Spark



1. SSH to the Master Node.

2. Add the following parameter on /usr/lib/hive/bin/hive file (at the end of section " # cli specific code")

$ sudo vi /usr/lib/hive/bin/hive

 

for f in ${SPARK_HOME}/jars/*.jar; do

     CLASSPATH=${CLASSPATH}:$f;

done

 

 



3. Add the Spark dependencies to Hive  (Jar version can vary with each EMR version):

 

$ sudo ln -s /usr/lib/spark/jars/scala-library-2.11.12.jar /usr/lib/hive/lib/

$ sudo ln -s /usr/lib/spark/jars/spark-core_2.11-2.4.3.jar /usr/lib/hive/lib/

$ sudo ln -s /usr/lib/spark/jars/spark-network-common_2.11-2.4.3.jar /usr/lib/hive/lib/



 



4. Move all the Hive Jars from $SPARK_HOME/jars  (On the backup directory)



$ mkdir -p /home/hadoop/spark-hive-jar-backup/

$ sudo mv /usr/lib/spark/jars/hive-*.jar /home/hadoop/spark-hive-jar-backup/



5. Allow Yarn to cache necessary Spark dependency jars on nodes so that it does not need to be distributed each time when an application runs.

Upload all jars in $SPARK_HOME/jars to hdfs folder (for example:hdfs:///<MasterNodeDNS:8020/spark-jars) and add following in hive-site.xml

 

    5.a. Upload Jars into hdfs folder (example /spark-jars)

            $ hdfs dfs -mkdir /spark-jars

            $ hdfs dfs -chmod 755 /spark-jars

            $ hdfs dfs -copyFromLocal /usr/lib/spark/jars/* /spark-jars



    5.b. Add the following properties on hive-site.xml



            $ sudo vi /etc/spark/conf/hive-site.xml

 

                <property>

                  <name>spark.yarn.jars</name>

                  <value>hdfs://<MasterNodeDNS>:8020/spark-jars/*</value>

                </property>

 

6. Stop and Start Hive, Spark services:

        $ sudo stop hive-hcatalog-server

        $ sudo stop hive-server2

        $ sudo start hive-hcatalog-server

        $ sudo start hive-server2

        $ sudo stop spark-history-server

        $ sudo start spark-history-server

 

7. Start Hive cli and set Spark as it execution engine:

    $ hive

    $ set hive.execution.engine=spark;

You can also make spark as default execution engine for hive by adding following property on /etc/hive/conf/hive-site.example

 

If you wish to set this permanently (or any Hive preferences for that matter) you will need to add the following to the hive-site.xml file located at /etc/hive/conf/hive-site.xml:

 

  <property>

    <name>hive.execution.engine</name>

    <value>spark</value>

  </property>

 

8. Run test job from hive cli:

    hive> create table test (a int);

    hive> insert into table test values (1);

 

You will see message like below:

Starting Spark Job = c0af76b0-23b7-4371-a70e-a5566827752d

 



9. Also you can check the Resource-manager and Spark history server web UI to confirm the Spark engine was utilized.

 





10. Test job from beeline:



0: jdbc:hive2://localhost:10000> set hive.execution.engine=spark;

No rows affected (0.005 seconds)

 

0: jdbc:hive2://localhost:10000> set hive.execution.engine;

+------------------------------+

|             set              |

+------------------------------+

| hive.execution.engine=spark  |

+------------------------------+

1 row selected (0.009 seconds)

 

0: jdbc:hive2://localhost:10000> create table beeline (a int, b varchar(3));

command(queryId=hive_20191210150603_8c2793be-4be8-4815-b8e2-9f4dd65eb719); Time taken: 0.669 seconds

INFO  : OK

No rows affected (0.773 seconds)

 

0: jdbc:hive2://localhost:10000> insert into table beeline values(1, '23');

 

INFO  : Completed compiling command(queryId=hive_20191210150614_3bde21e4-68f6-4bc5-b694-003019b6229b); Time taken: 1.327 seconds

INFO  : Running with YARN Application = application_1575988278965_0006

Status: Running (Hive on Spark job[0])

003019b6229b); Time taken: 22.563 seconds

INFO  : OK

No rows affected (23.9 seconds)

0: jdbc:hive2://localhost:10000>



 



Spark UI:






If you want change the Spark configuration, please consider changing the following values on /etc/spark/conf/spark-default.conf or you can add them in Hive session.



------------------------

spark.executor.cores          

spark.executor.memory    

spark.yarn.executor.memoryOverhead

spark.executor.instances

--------------------------

 

Reference:

1. https://cwiki.apache.org/confluence/display/Hive/Hive+on+Spark%3A+Getting+Started

2. https://www.linkedin.com/pulse/hive-spark-configuration-common-issues-mohamed-k

3. https://spark.apache.org/docs/latest/sql-distributed-sql-engine.html#running-the-spark-sql-cli

4. https://docs.cloudera.com/documentation/enterprise/latest/topics/admin_hos_tuning.html