To run experiments, you need to first set up your ssh proxy using:
```
ssh -f -N -D 1080 user@tembo.cs.uwaterloo.ca
```
, then configuring your browser to use an unauthenticated SOCKS5 proxy on port 1080. You can swap the port if you like, but you must be consistent between your browser setting and the ssh command.

There are two key machines involved in orchestrating the benchmarks: 
- Jenkins (http://192.168.152.225:8080)
- Storm UI (http://192.168.152.127:8080)

The Jenkins machine actually launches the benchmark via Sentinel, but the UI machine allows you to see performance properties while the machine is running.

## Goals:
1. Remove the campaign_processor bottleneck, if possible. Can we parallelize it more efficiently? If not, can we just scale it by adding more parallelism, or is there an upper bound on how fast it can go?
2. Try to push nearly 1 Gbit/sec of network traffic through the system, since that is the upper bound on how fast tuples can be sent. If we max out on CPU first, that is OK, but ideally, we want to be constrained by hardware resources so we can compare Storm/Spark/Flink under heavy load.

## Starting a Run

You should log into jenkins using the details I've provided in Slack. Afterwards, you will be faced with a jobs interface:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/jenkins_ui.png|alt=jenkins_ui]]

Scroll down to the very bottom, and click on the YSB Storm link. That will take you to this page:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/ysb_storm_job.png|alt=storm_job]]

Click on configure in the top-left panel, and scroll down until you hit the execute script:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/storm_config.png|alt=storm_config]]

In this page, you can set the length of the experiment, the number of tuples emitted per second per process per machine and the number of benchmarking processes on said machines, as well as the parallelism level for each of the bolts. The upper limit of tuples that can be emitted per process is around 40,000... setting a number higher than this will result in an error and a failed run. To emit more tuples, you will need to add more processes, which can also be configured. Note that tuple emission and tuple emit process count are per benchmark machine, so increasing these numbers has a 7-fold effect (there are 7 benchmark machines). As you push Storm harder, you will need to first decrease the number of tuples emitted per process and increase the number of processes, and then slowly increase the number of tuples emitted per process until you reach 40,000... and repeat. Increasing too fast will make it difficult to determine where the bottlenecks are because everything will be overloaded.

After making the desired changes, click 'Save'. Then you click 'Build Now' in the upper left pane. This will kick off a build via Sentinel. Sentinel will apply your chosen parameters to the Storm code, kill any running storm jobs, wipe Redis and Kafka, compile the storm code, deploy the job, and start the benchmarking processes. Sentinel will record the parameters you have selected, the storm configuration, and the storm metrics shown in the UI, storing the results as JSON in the stormysb PostgreSQL database on tem125. You can access this using:

```
$ psql -U postgres stormysb 
```
, though this more for an audit trail later and it is simpler to monitor results via the Storm UI, as discussed below. To get a console log for the running job, you can click on the build number while the build is running and click console output, which will show you what Sentinel is doing.


## Monitoring a Run

On the storm machine, you should click on the topology to get further details:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/ui_topology.png|alt=ui_topology]]

From here, you can see key breakdown characteristics:
[[https://github.com/bglasber/streaming-benchmarks/blob/master/images/ui_topology_details.png|alt=ui_topology_breakdown]]
The blue box shows the number of tuples sent through the system (emitted/transferred). The red box indicates the number of tuples that successfully made it through the entire pipeline (acked), and the purple box indicates the number of tuples that timed out before they could be fully processed (default of 30 seconds, and will be re-sent). The green box shows how loaded the bolts are in terms of capacity as well as a tuple's average processing time.

To figure out how fast we are sending tuples (since the emission number chosen in Jenkins is unreliable), you can check the emitted number on the spout at some times t1 and t2 (t1 < t2), and then compute the difference in tuples over the difference in time (tuples_emitted_after - tuples_emitted_before ) / (t2 - t1). You'll want to compute this over a 30 second window or so to get a reasonable estimate of the processing rate.

The number of failed tuples is important because it suggests that Storm may be overloaded. Note that tuples may fail at the start due to redis_join needing to retrieve data from Redis before it can be an effective cache, so we discount the first minute or two of failures. However, if this number keeps increasing afterward, then we are overloaded and need to increase parallelism. Another indicator that we need to increase parallelism is if the capacity of a bolt is close to 1 --- since that means it is processing data as fast as it can and there is always data available. Note that redis_join may start close to 1 and then decrease --- this is due to the cache effect and storm backpressure (Don't discount it, but consider it after, say, 10 minutes) --- the key thing to note is what the highest capacity node is, and try to increase its parallelism.   

Note that the campaign_processor bolt has by far the highest parallelism, and yet it still frequently maxes out on capacity. This could be because of Redis, though when I checked Redis the CPU usage on it was < 5% and we were getting ~5 MBits/sec of traffic. Therefore, I suspect that the high capacity is likely due to inefficiencies in how the campaign_processor bolt works (doesn't parallelize well, doesn't batch, etc.), but it could also be due to Redis context switching between threads and never really doing work (unlikely). This makes Meyyappan's idea to improve it even more compelling. Any other ideas to improve the bolt would be great, and likely lead to huge performance improvements.

To see if we have maxed out Storm itself, we should consult the network and CPU load of the benchmark machines, Storm, and Kafka. nload is installed on most machines (if it isn't, feel free to install it) and shows network traffic --- the cards are 1 Gbit/sec so you should be able to get fairly close to that rate on the machines. Similarly, we should be able to get fairly close to 100% CPU usage across at least component in the system (assuming we can fix the campaign_processor bottleneck or it keeps scaling...) --- right now we are seeing around 14% of Storm/Kafka's CPUs being used and 10% of their memory (can use $ top to see these results during a run). Note that top shows CPU usage NOT normalized by the number of CPUs, so you will need to consider the number of CPUs on that machine (12 on some (tem27), and 24 on others (tem93)) to see how utilized the CPU is. 