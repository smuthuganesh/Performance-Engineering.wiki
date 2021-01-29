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
