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

ss -s

/sbin/sysctl -a | grep fs.file-max

ulimit -n

cat /proc/sys/net/ipv4/ip_local_port_range

cat /proc/sys/net/ipv4/tcp_tw_reuse

/sbin/sysctl -a | grep net.ipv4.tcp_tw_reuse

show sys connection cs-client-addr <ipaddr>

ip arp
mac ad xxx.
int xxxx
in eth1/32 counters errors
 show int ethernet 1/8
rface resets
Test-NetConnection xxxx -port 443

perf record -g -p (PID) 
perf record -e page-faults -p PID -g -- sleep 120
perf record -e context-switches -p PID -g -- sleep 5
perf record -e block:block_rq_insert -a -g -- sleep 60

java -XX:NativeMemoryTracking=summary HelloWorld
		-XX:NativeMemoryTracking=[off|summary|detail]

jcmd 100277 VM.native_memory
jcmd 100277 VM.native_memory baseline
jcmd 100277 VM.native_memory detail.diff
jcmd 100277 VM.native_memory summary.diff


cat /proc/meminfo | grep Huge
cat /proc/sys/vm/swappiness
/etc/sysctl.conf vm.swappiness, vm.nr_hugepages