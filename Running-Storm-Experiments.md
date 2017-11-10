To run experiments, you need to first set up your ssh proxy using:
```
ssh -f -N -D 1080 user@tembo.cs.uwaterloo.ca
```
, then configuring your browser to use an unauthenticated SOCKS5 proxy on port 1080. You can swap the port if you like, but you must be consistent between your browser setting and the ssh command.

There are two key machines involved in orchestrating the benchmarks: 
- Jenkins (http://192.168.152.225:8080)
- Storm UI (http://192.168.152.127:8080)

The Jenkins machine actually launches the benchmark via Sentinel, but the UI machine allows you to see performance properties while the machine is running.
