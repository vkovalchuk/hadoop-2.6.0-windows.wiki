Hadoop cluster is installed in a cloud and its provider (e.g.OpenStack) has created private network in 172.x range accessible via NAT. Edge node (a "client" computer that only reads / writes HDFS files and submits YARN jobs) is outside in "external" private network, let's say 10.x. When HDFS client code attempts to read HDFS file, it connects successfully to name node (via external IP/NAT) and reads list of *internal IP* for data nodes holding relevant blocks. Then all the attempts to access internal IP fail, "no route to host".

NOTE: In my case this NAT maps 1 internal IP to 1 separate "external" IP. This mapping is persistent. Also external IPs are exposed in "external" DNS. YMMV.

Solution:  
    1. Run Sock server at remote machine:
> ssh  -D 0.0.0.0:10000 user@mydatanode cat

    2. Add the following to Hadoop etc/core-site.xml file:
> \<property\>  
>   \<name\>fs.default.name\</name\>  
>   \<value\>hdfs://namenode.internal.ip:8020/\</value\>\</property\>  
> \<property\>  
>   \<name\>mapred.job.tracker\</name\>  
>   \<value\>mapred.internal.ip:8010\</value\>\</property\>  
> \<property\>  
>   \<name\>hadoop.rpc.socket.factory.class.default\</name\>  
>   \<value\>org.apache.hadoop.net.SocksSocketFactory\</value\>\</property\>  
> \<property\>  
>   \<name\>hadoop.socks.server\</name\>  
>   \<value\>mydatanode:10000\</value\>\</property\>  

    3. (Optional) for [Spark code workaround](http://blog.sequenceiq.com/blog/2014/03/07/read-from-hdfs/) (thanks Janos Matyas) add  
> \<property\>  
>   \<name\>dfs.client.use.legacy.blockreader\</name\>  
>   \<value\>true\</value\>\</property\>  
to avoid java.lang.IllegalStateException: Must not use direct buffers with InputStream API