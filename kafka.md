####  查看topic情况

`bin/kafka-topics.sh --list --zookeeper localhost:2181`

```
[root@1d77192bbf03 kafka_2.13-2.5.0]# bin/kafka-topics.sh --list --zookeeper localhost:2181
abc
[root@1d77192bbf03 kafka_2.13-2.5.0]#
```
---

####  接受消息

`bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic abc --from-beginning`

```
 bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic abc --from-beginning
```
---

#### 发送消息

`bin/kafka-console-producer.sh --broker-list localhost:9092 --topic abc`

```
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic abc
```
---

#### 查看kafka的消费情况

`./bin/kafka-run-class.sh kafka.tools.ConsumerOffsetChecker --zookeeper 10.220.189.152:2181 --group elasticsearch  --topic abc_report`

```
[root@p59545v bin]# ./kafka-run-class.sh kafka.tools.ConsumerOffsetChecker --zookeeper 10.220.189.152:2181 --group elasticsearch  --topic abc_report
Group           Topic                          Pid Offset          logSize         Lag             Owner
elasticsearch   abc_report                   0   734848          735702          854             elasticsearch_localhost-1628559566333-5c5ce104-0
```

列出了所有消费者组的所有信息，

|列名|描述|备注|
|---|---|---|
|Group|消费者组||
|Topic|队列名||
|Pid|分区id||
|Offset|当前已消费的条数||
|LogSize|总条数||
|Lag|未消费的条数||
|Owner|消费ID||