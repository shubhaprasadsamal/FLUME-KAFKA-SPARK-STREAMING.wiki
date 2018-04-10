Welcome to the FLUME-KAFKA-SPARK-STREAMING wiki!

### Flume Command

flume-ng agent --name <agent name> --conf /home/shubhaprasadsamal/sparkstreaming/ --conf-file <config file name>

### Trigger Flume with a Basic (one-to-one) data flow model:

>> Problem Statement - One Source (NetCat) connect with one channel type Memory which is connect to one sink type logger

vi example.conf

# Name the components on this agent
a1.sources = r1

a1.sinks = k1

a1.channels = c1

# Describe/configure the source

a1.sources.r1.type = netcat

a1.sources.r1.bind = gw01.itversity.com

a1.sources.r1.port = 44444

# Describe the sink

a1.sinks.k1.type = logger

# Use a channel which buffers events in memory

a1.channels.c1.type = memory

a1.channels.c1.capacity = 1000

a1.channels.c1.transactionCapacity = 100

# Bind the source and sink to the channel

a1.sources.r1.channels = c1

a1.sinks.k1.channel = c1


flume-ng agent --name a1 --conf /home/shubhaprasadsamal/sparkstreaming/ --conf-file example.conf

>> Open another window:

telnet (or nc) gw01.itversity.com 44444

Hello World

Hello Shitansu

Good Morning

### Trigger Flume with a Multiplexing (one-to-many) data flow model:

>> Problem Statement - One source (exec) connect with two different channels (File & Memory) which is again connected with two different sink (HDFS & Logger)

a1.source = src

a1.sink = (snk1,snk2)

a1.channel = (chnl1,chnl2)

# Source Properties

a1.source.src.type = exec

a1.source.src.command = tail -F /opt/gen_logs/logs/access.log

# Sink Properties

a1.sink.snk1.type = hdfs

a1.sink.snk1.hdfs.path = hdfs://nn01.itversity.com:8020/user/shubhaprasadsamal/sparkstreaming/flume

a1.sink.snk2.type = logger

# Channel Properties

a1.channel.chnl1.type = file

a1.channel.chnl1.capacity = 1000

a1.channel.chnl1.transactionCapacity = 100



a1.channel.chnl2.type = memory

a1.channel.chnl2.capacity = 1000

a1.channel.chnl2.transactionCapacity = 100

# Source Channel connection

a1.source.src.channels = chnl1

a1.source.src.channels = chnl2

# Sink Channel Connection

a1.sink.snk1.channel = chnl1

a1.sink.snk2.channel = chnl2

### Error:

45/hadoop/lib/native/Linux-amd64-64:/usr/hdp/2.5.0.0-1245/hadoop/lib/native org.apache.flume.node.Application --name a1 --conf-file multiplexing1.conf
17/10/16 13:36:52 INFO node.PollingPropertiesFileConfigurationProvider: Configuration provider starting
17/10/16 13:36:52 INFO node.PollingPropertiesFileConfigurationProvider: Reloading configuration file:multiplexing1.conf
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl1.type
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl1.type = file
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink.snk1.type
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink.snk1.type = hdfs
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: source.src.channels
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.source.src.channels = chnl2
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl2.transactionCapacity
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl2.transactionCapacity = 100
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink.snk2.channel
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink.snk2.channel = chnl2
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink = (snk1,snk2)
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel = (chnl1,chnl2)
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: source.src.command
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.source.src.command = tail -F /opt/gen_logs/logs/access.log
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: source
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: 1.source = src
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: source.src.type
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.source.src.type = exec
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink.snk1.hdfs.path
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink.snk1.hdfs.path = hdfs://nn01.itversity.com:8020/user/shubhaprasadsamal/sparkstreaming/flume
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl1.capacity
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl1.capacity = 1000
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl1.transactionCapacity
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl1.transactionCapacity = 100
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink.snk2.type
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink.snk2.type = logger
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl2.type
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl2.type = memory
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: channel.chnl2.capacity
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.channel.chnl2.capacity = 1000
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Invalid property specified: sink.snk1.channel
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Configuration property ignored: a1.sink.snk1.channel = chnl1
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Agent configuration for 'a1' does not contain any channels. Marking it as invalid.
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Agent configuration invalid for agent 'a1'. It will be removed.
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Agent configuration for '1' does not contain any channels. Marking it as invalid.
17/10/16 13:36:52 WARN conf.FlumeConfiguration: Agent configuration invalid for agent '1'. It will be removed.
17/10/16 13:36:52 INFO conf.FlumeConfiguration: Post-validation flume configuration contains configuration for agents: []
17/10/16 13:36:52 WARN node.AbstractConfigurationProvider: No configuration found for this host:a1
17/10/16 13:36:52 INFO node.Application: Starting new configuration:{ sourceRunners:{} sinkRunners:{} channels:{} }