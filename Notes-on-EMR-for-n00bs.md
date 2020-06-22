- By default none of the nodes will allow external SSH traffic. The EC2 security group rules need to be edited to allow SSH from an external source IP.
- Changes to the security group apparently takes effect immediately without needing to bounce any of the EC2 instances. Awesome!
- At least one of the driver or worker nodes need to have more than 4 GB of memory to run Spark, YARN, etc while still having sufficient amount of free memory to install sparklyr dependencies.
- May need to install system dependencies such as {libcurl4-openssl,libssl,libxml2}-dev before all sparklyr dependencies could be installed.
- Fun with `spark_connect(method = "yarn-cluster")`: some extra configuration is needed for the cluster mode to work apparently. The one that ended up working for me (as of 04/06/2020) on a standard EMR cluster is the following:

```
Sys.setenv(SPARK_HOME="/usr/lib/spark")
Sys.setenv(YARN_CONF_DIR="/etc/hadoop/conf")
Sys.setenv(HADOOP_CONF_DIR="/etc/hadoop/conf")
Sys.setenv(SPARK_CONF_DIR="/etc/spark/conf")  # or possibly /etc/spark2/conf

config <- spark_config()
config$`sparklyr.shell.deploy-mode` <- "cluster"
config$`sparklyr.shell.files` <- "/etc/hive/conf/hive-site.xml"

sc <- spark_connect(master = "yarn-cluster", config = config, spark_home = "/usr/lib/spark")
```

which is largely inspired by a long discussion in https://github.com/sparklyr/sparklyr/issues/1413 where a number of folks heroically jumped in to help others having config issues with cluster mode. Anyways, it was not exactly straightforward.
- May need to make tez-related jar files and config files available in `/usr/lib/hadoop`, `/etc/hadoop/conf`, etc...