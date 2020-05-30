If you set "hive.blobstore.optimizations.enabled=true", the hive job directly writes data to s3 using TEZ engine so it does not use hadoop distcp.  But if you set "hive.blobstore.optimizations.enabled=false", the hive job writes data to hdfs using TEZ engine, and hadoop distcp job is initiated and it copies the data from hdfs staging area to s3.  You can see through yarn web UI or "yarn application --list" command that one mapreduce job is initiated while running the hive job when you set "hive.blobstore.optimizations.enabled=false". The virtual memory error happened while executing the distcp job and that is why you did not get the error when you set "hive.blobstore.optimizations.enabled=true". 


Optimization settings in case of memory failures - 

<<<<-------  Setting these at the session level - While executing hive queries -->>>>>>>>>>

        set tez.grouping.min-size=167772;
        set hive.tez.container.size=10752;
        set tez.am.resource.memory.mb=15360;

<<<<<<<<<<<<<<<<---------- Setting these at the EMR Cluster level ------>>>>>>>>>>>>>>>>>>>

These configurations has to be configured while provisioning a new EMR Cluster.

    /etc/tez/conf/tez-site.xml

                <property>
                  <name>tez.am.resource.memory.mb</name>
                  <value>15360</value>
                </property>
                <property>
                  <name>tez.grouping.min-size</name>
                  <value>167772</value>
                </property>

    /etc/hive/conf/hive-site.xml

                <property>
                  <name>hive.tez.container.size</name>
                  <value>10752</value>
                </property>
