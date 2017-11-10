To run experiments, you need to first set up your ssh proxy using:
```
ssh -f -N -D 1080 user@tembo.cs.uwaterloo.ca
```
, then configuring your browser to use an unauthenticated SOCKS5 proxy on port 1080. You can swap the port if you like, but you must be consistent between your browser setting and the ssh command.

There are two key machines involved in orchestrating the benchmarks: 
- Jenkins (http://192.168.152.225:8080)
- Storm UI (http://192.168.152.127:8080)

The Jenkins machine actually launches the benchmark via Sentinel, but the UI machine allows you to see performance properties while the machine is running.

## Monitoring a Run

On the storm machine, you should click on the topology to get further details:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/ui_topology.png|alt=ui_topology]]

From here, you can see key breakdown characteristics:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/ui_topology_breakdown.png|alt=ui_topology_breakdown]]

