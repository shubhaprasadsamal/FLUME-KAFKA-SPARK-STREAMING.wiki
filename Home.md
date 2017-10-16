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


