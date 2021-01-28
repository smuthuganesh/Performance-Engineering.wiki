 ps -mo pid,lwp,stime,time,pcpu -C java | more

LWP 55419 (decimal) = NID 0xD87B (HEX)

top

free -h

pmap

      /u01/app/java/jdk1.8.0_251/bin/jstack -l 52601

      /u01/app/java/jdk1.8.0_251/bin/jmap -F -dump:live,format=b,file=heap.bin 52601

      /u01/app/java/jdk1.8.0_251/bin/jcmd 52601 GC.heap_dump dump.hprof

net group /dom

net user /dom

netsh interface ipv4 show subinterface

ssh -n -q       xxx   id xxx