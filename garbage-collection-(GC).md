# GC Log Format
## OS version & bits
## Physical Memory
## JVM Vendor
## Java version
## Bits
## Garbage Collectors for Java (GC Algorithm)
## GC/Memory related JVM arguments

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
* permanent generation} perm/Permanent
* old generation}-Xmn-Xmx>  Tenured
* young generation}-Xmn> Eden Space
* young generation}-Xmn> Survivor Space #1
* young generation}-Xmn> Survivor Space #2
* Metaspace-XX:MetaspaceSize
* -Xss

# Free GC Tools
* https://gceasy.io/
* https://github.com/chewiebug/GCViewer
* https://developer.ibm.com/javasdk/tools/
* http://www.javaperformancetuning.com/tools/hpjmeter/index.shtml
* https://code.google.com/archive/a/eclipselabs.org/p/garbagecat
