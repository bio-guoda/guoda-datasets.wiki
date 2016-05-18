## Directory structure

* Need to separate un-changed source data from modifications and enhancements that we make - a traditional approach is a top level directory (/data) in a project where everything under it is straight from the source. In our case in HDFS, perhaps a top level directory named "datasets". Straight from the source here is open for discussion. If truely "as downloaded" then probably this should be a ceph bucket and not in HDFS. If it's the best representation parquet then it should be here.
* For enhancements, we should store those under a separate tree. Perhaps "guoda-datasets"
