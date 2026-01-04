# TP9_big_data
#Part 1
nc -lk 9999
Welcome to Ubuntu 24.04.3 LTS (GNU/Linux 5.15.167.4-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Sun Jan  4 21:00:07 CET 2026

  System load:  0.52                Processes:             55
  Usage of /:   0.6% of 1006.85GB   Users logged in:       0
  Memory usage: 11%                 IPv4 address for eth0: 172.27.18.247
  Swap usage:   0%

 * Strictly confined Kubernetes makes edge and IoT secure. Learn how MicroK8s
   just raised the bar for easy, resilient and secure K8s cluster deployment.
################################################################
################################################################
#Part 2

meriem@DESKTOP-HA3K5BP:~$ spark-shell
26/01/04 21:00:34 WARN Utils: Your hostname, DESKTOP-HA3K5BP resolves to a loopback address: 127.0.1.1; using 172.27.18.247 instead (on interface eth0)
26/01/04 21:00:34 WARN Utils: Set SPARK_LOCAL_IP if you need to bind to another address
Setting default log level to "WARN".
To adjust logging level use sc.setLogLevel(newLevel). For SparkR, use setLogLevel(newLevel).
26/01/04 21:00:48 WARN NativeCodeLoader: Unable to load native-hadoop library for your platform... using builtin-java classes where applicable
Spark context Web UI available at http://172.27.18.247:4040
Spark context available as 'sc' (master = local[*], app id = local-1767556851439).
Spark session available as 'spark'.
Welcome to
      ____              __
     / __/__  ___ _____/ /__
    _\ \/ _ \/ _ `/ __/  '_/
   /___/ .__/\_,_/_/ /_/\_\   version 3.4.2
      /_/

Using Scala version 2.12.17 (OpenJDK 64-Bit Server VM, Java 11.0.29)
Type in expressions to have them evaluated.
Type :help for more information.

scala> import org.apache.spark._
import org.apache.spark._

scala> import org.apache.spark.streaming._
import org.apache.spark.streaming._

scala>

scala> val ssc = new StreamingContext(sc, Seconds(5))
warning: one deprecation (since Spark 3.4.0); for details, enable `:setting -deprecation' or `:replay -deprecation'
ssc: org.apache.spark.streaming.StreamingContext = org.apache.spark.streaming.StreamingContext@a741f59

scala>

scala> val lines = ssc.socketTextStream("localhost", 9999)
lines: org.apache.spark.streaming.dstream.ReceiverInputDStream[String] = org.apache.spark.streaming.dstream.SocketInputDStream@2808ca34

scala>

scala> // تحويل النصوص إلى كلمات

scala> val words = lines.flatMap(_.split(" "))
words: org.apache.spark.streaming.dstream.DStream[String] = org.apache.spark.streaming.dstream.FlatMappedDStream@703b5790

scala>

scala> // حساب التكرارات

scala> val pairs = words.map(word => (word, 1))
pairs: org.apache.spark.streaming.dstream.DStream[(String, Int)] = org.apache.spark.streaming.dstream.MappedDStream@c8f756e

scala> val wordCounts = pairs.reduceByKey(_ + _)
wordCounts: org.apache.spark.streaming.dstream.DStream[(String, Int)] = org.apache.spark.streaming.dstream.ShuffledDStream@4f951635

scala>

scala> // طباعة النتائج

scala> wordCounts.print()

scala>

scala> ssc.start()

scala> ssc.awaitTermination()
26/01/04 21:01:16 WARN RandomBlockReplicationPolicy: Expecting 1 replicas with only 0 peer/s.
26/01/04 21:01:16 WARN BlockManager: Block input-0-1767556876400 replicated to only 0 peer(s) instead of 1 peers
-------------------------------------------
Time: 1767556875000 ms
-------------------------------------------

-------------------------------------------
Time: 1767556880000 ms
-------------------------------------------
(9999,2)
(-lk,2)
(nc,2)

-------------------------------------------
Time: 1767556885000 ms
-------------------------------------------
-------------------------------------------
Time: 1767557065000 ms
-------------------------------------------

-------------------------------------------
Time: 1767557070000 ms
-------------------------------------------

26/01/04 21:04:32 WARN RandomBlockReplicationPolicy: Expecting 1 replicas with only 0 peer/s.
26/01/04 21:04:32 WARN BlockManager: Block input-0-1767557072200 replicated to only 0 peer(s) instead of 1 peers
-------------------------------------------
Time: 1767557075000 ms
-------------------------------------------
(hello,1)

-------------------------------------------
Time: 1767557080000 ms
-------------------------------------------

-------------------------------------------
Time: 1767557085000 ms
-------------------------------------------

26/01/04 21:04:49 WARN RandomBlockReplicationPolicy: Expecting 1 replicas with only 0 peer/s.
26/01/04 21:04:49 WARN BlockManager: Block input-0-1767557088800 replicated to only 0 peer(s) instead of 1 peers
-------------------------------------------
Time: 1767557090000 ms
-------------------------------------------
(big,1)
(data,1)

   https://ubuntu.com/engage/secure-kubernetes-at-the-edge

This message is shown once a day. To disable it please create the
/home/meriem/.hushlogin file.
meriem@DESKTOP-HA3K5BP:~$ nc -lk 9999
hello
big data
