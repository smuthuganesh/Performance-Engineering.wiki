# GC Log Format
## OS version & bits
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

## Footprint - Memory and CPU consumption

# Enable GC logs
`-XX:+PrintGC (alias -verbose:gc) OR -XX:+PrintGCDetails`   
`-XX:+PrintGCDateStamps`   
`-XX:+PrintGCTimeStamps `   
`-Xloggc:/app/logs/gc-%t.log`   
`-XX:+UseGCLogFileRotation -XX:NumberOfGCLogFiles=5 -XX:GCLogFileSize=2M`   

# Java Memory
* Young	Old	Metaspace
*  -Xmn
* <---->
*  -Xmx	          -XX:MetaspaceSize    -Xss
* <-------------><-------->         <------>

# Free GC Tools
* https://gceasy.io/
* https://github.com/chewiebug/GCViewer
* https://developer.ibm.com/javasdk/tools/
* http://www.javaperformancetuning.com/tools/hpjmeter/index.shtml
* https://code.google.com/archive/a/eclipselabs.org/p/garbagecat
