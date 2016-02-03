deb http://bigtop-repos.s3.amazonaws.com/releases/1.0.0/debian/8/x86_64	bigtop contrib

# wget -O /etc/apt/sources.list.d/bigtop.list http://www.apache.org/dist/bigtop/stable/repos/debian8/bigtop.list

# wget -O- http://www.apache.org/dist/bigtop/stable/repos/GPG-KEY-bigtop | apt-key add -

# apt-cache search hadoop

# apt-get install hadoop\* flume-* mahout\* oozie\*

$ sudo /etc/init.d/hadoop-hdfs-namenode init

for i in hadoop-hdfs-namenode hadoop-hdfs-datanode ; do sudo service $i start ; done

NO for i in hadoop-hdfs-datanode hadoop-hdfs-jornalnode hadoop-hdfs-namenode hadoop-hdfs-secondarynamenode hadoop-hdfs-zkfc ; do sudo service $i start ; done

NO for x in `cd /etc/init.d ; ls hadoop-*` ; do sudo service $x stop ; done

sudo rm -rf /var/log/*hadoop*/*

```

```