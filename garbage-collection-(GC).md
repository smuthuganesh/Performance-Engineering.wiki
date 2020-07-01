#### Identify the live objects in the memory heap
#### Reclaim resources held by dead objects
#### Periodically relocate live objects

# GC Log Format
## OS version & bits 
### cat /etc/redhat-release
### uname -a
## Physical Memory
### free -h
## CPU
### cat /proc/cpuinfo | grep name
### lscpu
## Huge Pages
### cat /proc/meminfo | grep Huge
## JVM Vendor
## Java version
## Bits
### /u01/app/java/jdk1.8.0_251/bin/java -version
## Garbage Collectors for Java (GC Algorithm)
## GC/Memory related JVM arguments
### ps -aef | grep weblogic

# Classification of Collectors
## Concurrent - performs garbage collection work concurrently with the application's own execution
### 00,01,10,11
## Parallel - uses multiple CPUs to perform garbage collection
## Stop-the-world - performs garbage collection while the application is completely stopped (opposite of concurrent)
## Monolithic - performs the entire collection work in a single indivisible step
## Incremental - performs a garbage collection operation or phase as a series of smaller discrete operations with (potentially long) gaps in between
## Mostly - means sometimes it isn't (usually means a different fall back mechanism exists)
## Conservative - if if is unaware of some object references at collection time, or is unsure about whether a field is a reference or not
## Precise - if it can fully identify and process all object references at the time of collection

# KPIs
## Latency - GC Pause Time
### Duration in ms ### Number of GCs ### Average ### Percentage
1. 0 - 100
2. 100 - 200
3. 200 - 300
4. Total GC Pause in ms ### GC counts

## Throughput - percentage of time spend in GC activity
1. Minor GC: It’s also called as Scavenge GC. This is the GC, which collects garbage from the Young Generation.
2. Major GC: This GC collects garbage from the Old Generation
3. Full GC: This GC collects garbage from all regions i.e. Young, Old, Perm, Metaspace.

## Footprint - Memory and CPU consumption

# Enable GC logs
`-XX:+PrintGC (alias -verbose:gc) OR -XX:+PrintGCDetails`   
`-XX:+PrintGCDateStamps`   
`-XX:+PrintGCTimeStamps `   
`-Xloggc:/app/logs/gc-%t.log`   
`-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=2M`   

# Utility Tool - Dynamic capture
`nohup jstat -gc -t $PID 15s > jstat.log 2>&1 &`

# Java Memory
* permanent generation}-XX:PermSize -XX:MaxPermSize> perm/Permanent
* JVM Heap]old generation}-Xms -Xmx>  Tenured
* JVM Heap]young generation}-Xmn> Eden Space
* JVM Heap]young generation}-Xmn> Survivor Space 0
* JVM Heap]young generation}-Xmn> Survivor Space 1
* Metaspace-XX:MetaspaceSize
* -Xss

# Free GC Tools
* https://gceasy.io/
* https://github.com/chewiebug/GCViewer
* https://developer.ibm.com/javasdk/tools/
* http://www.javaperformancetuning.com/tools/hpjmeter/index.shtml
* https://code.google.com/archive/a/eclipselabs.org/p/garbagecat
