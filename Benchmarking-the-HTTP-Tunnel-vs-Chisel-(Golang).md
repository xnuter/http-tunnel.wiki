### Methodology

Using an 8-cores instance with the following cpu-sets to isolate components, but at the same time to avoid rule out network delays/noise:

* Cores 0-1: nginx (serves `10kb` of payload per request)
* Cores 2-3: HTTP proxy (either HTTP Tunnel or Chisel)
* Cores 4-7: [perf-gauge](https://github.com/xnuter/perf-gauge) - load generator.

### Nginx configuration

```
worker_processes 2;
worker_cpu_affinity 00000001 00000010;
```

### Setting up cpu-sets

Install the Linux package:
```
apt-get install cgroup-tools
```

Then create a CPU set for the benchmarking tool:
```
sudo cgcreate -t $USER:$USER -a $USER:$USER  -g cpuset:perfgauge
echo 4-7 > /sys/fs/cgroup/cpuset/perfgauge/cpuset.cpus
echo 0 > /sys/fs/cgroup/cpuset/perfgauge/cpuset.mems
```

### Prometheus

`perf-gauge` can emit metrics to `Prometheus`. To launch a stack you can use https://github.com/xnuter/prom-stack
I just forked `prom-stack` and removed anything but `prometheus`, `push-gateway` and `kibana`. You can clone the stack and just launch `make`.

Then set the variable with the host, for instance:

```
export PROMETHEUS_HOST=10.138.0.2
```

### Baseline 

First of all, let's see how much load can be generated directly to `nginx` as well as what the latency numbers are.
A single instance of `perf-gauge` generates `~18,000-20,000 rps` at most, that's why we need to launch two of them:

```
for i in 1..2
do
cgexec -g cpuset:perfgauge --sticky \
        perf-gauge \
             --concurrency 4 \
             --rate 1000 --rate_step 1000 --rate_max 15000 \
             --max_iter 5 \
             --duration 60s \
             --name nginx-direct \
             --prometheus $PROMETHEUS_HOST:9091 \
             http https://local-nginx.org/10kb --conn_reuse --ignore_cert &
done
```

Let me explain the parameters:

* `--concurrency 4` - four clients generating load concurrently
* `--duration 60s` - step duration `60s`
* `--rate 1000 --rate_step 1000 --rate_max 15000` - start with rate 1000 rps, then add 1000 rps after each step until it reaches 15k.
* `--max_iter 5` - once the max rate is achieved, do `5` iterations at this max rate
* `--name nginx-direct` - name of the test (used for reporting metrics)
* `--prometheus $PROMETHEUS_HOST:9091` - push-gateway `host:port` to send metrics to Prometheus.
* `http https://local-nginx.org/10kb --conn_reuse --ignore_cert` - run in `http` mode to the given endpoint, reusing connections and not checking TLS certs. 


Which prints something like this:

```
Test: nginx-direct
Duration 60.011393809s
Requests: 773201
Request rate: 12884.237 per second
Success rate: 100.000%
Total bytes: 7.7 GB
Bitrate: 1030.739 Mbps
Summary:
200 OK: 773201
Latency:
Min    :   74µs
p50    :  226µs
p90    :  428µs
p99    : 1732µs
p99.9  : 2071µs
p99.99 : 2161µs
Max    : 2171µs
Mean   :  296µs
StdDev :  273µs
```

and in Kibana we can see:

![](https://raw.githubusercontent.com/xnuter/http-tunnel/master/misc/benchmarks/baseline-nginx.png)

Let me briefly explain the graph:

* RPS (on the right) goes up from 1000 rps to ~25k (the maximum it can)
* On the left you can see how `p50`, `p90` and `p99` change with the request rate.

So the max RPS was ~26k. Also we can see that while `p50` and `p90` were stable while the load was growing from `1k rsp` to `26k rps`, `p99` went up from `~500µs` to `~1,700µs` (i.e. `1.7ms`).

Okay, let's now see how placing a proxy in between `perf-gauge` and `nginx` would affect latency and throughput.

### HTTP Tunnel benchmark

Let's launch the `http-tunnel` (using only cores #2 and #3):

```
sudo cgcreate -t $USER:$USER -a $USER:$USER  -g cpuset:httptunnel
echo 2-3 > /sys/fs/cgroup/cpuset/httptunnel/cpuset.cpus
echo 0 > /sys/fs/cgroup/cpuset/httptunnel/cpuset.mems

cgexec -g cpuset:httptunnel http-tunnel --bind 0.0.0.0:8080 http
```

And then run the `perf-gauge`:

```
for i in 1..2
do
cgexec -g cpuset:perfgauge --sticky \
        perf-gauge \
             --concurrency 4 \
             --rate 1 --rate_step 1000 --rate_max 30000 \
             --max_iter 5 \
             --duration 6s \
             --name http-tunnel-rust \
             --prometheus $PROMETHEUS_HOST:9091 \
             http https://local-nginx.org/10kb --conn_reuse --ignore_cert \
             --tunnel http://localhost:8080 &
done
```

At the end we'll get something like:

```
Test: http-tunnel-rust
Duration 60.013661727s
Requests: 585135
Request rate: 9750.030 per second
Success rate: 100.000%
Total bytes: 5.9 GB
Bitrate: 780.002 Mbps
Summary:
200 OK: 585135
Latency:
Min    :  109µs
p50    :  315µs
p90    :  562µs
p99    : 1791µs
p99.9  : 2245µs
p99.99 : 2368µs
Max    : 2384µs
Mean   :  394µs
StdDev :  283µs
```

and metrics reported to Prometheus:

![](https://raw.githubusercontent.com/xnuter/http-tunnel/master/misc/benchmarks/http-tunnel-rust.png)

So we can see, that the max throughput went down to `~19,5k rps`, `p50` went up from `226µs` to `315µs`, `p90` from `428µs` to `562µs`, while `p99` was roughly the same (however the `p99.99` also went up `~200µs`). 

Okay, it's not free but seems to be acceptable. Let's see what is `chisel` tax.

### Benchmarking Chisel (golang)

I picked `chisel` as one of the most popular HTTP tunnels written in Golang: https://github.com/jpillora/chisel

```
sudo cgcreate -t $USER:$USER -a $USER:$USER  -g cpuset:chisel
echo 2-3 > /sys/fs/cgroup/cpuset/chisel/cpuset.cpus
echo 0 > /sys/fs/cgroup/cpuset/chisel/cpuset.mems

cgexec -g cpuset:chisel --sticky ./chisel server --port 8081 --proxy https://local-nginx.org --keepalive 2h
```

And then again run `perf-gauge`:

```
for i in 1..2
do
cgexec -g cpuset:perfgauge --sticky \
        perf-gauge \
             --concurrency 4 \
             --rate 1000 --rate_step 1000 --rate_max 15000 \
             --max_iter 5 \
             --duration 60s \
             --name chisel \
             --prometheus $PROMETHEUS_HOST:9091 \
             http https://localhost:8081 --conn_reuse --ignore_cert &
done
```

which yields:

```
Duration 60.01151957s
Requests: 220602
Request rate: 3675.994 per second
Success rate: 100.000%
Total bytes: 2.2 GB
Bitrate: 294.080 Mbps
Summary:
200 OK: 220602
Latency:
Min    :  217µs
p50    :  949µs
p90    : 1655µs
p99    : 2798µs
p99.9  : 4355µs
p99.99 : 4735µs
Max    : 4768µs
Mean   : 1052µs
StdDev :  491µs
```

and

![](https://raw.githubusercontent.com/xnuter/http-tunnel/master/misc/benchmarks/chisel.png)

Okay, the max throughput was around `7.5k rps` and the latencies are substantially higher. Let's summarize it.

### Summary

|   | p50  | p90   | p99   | p99.99  |  Throughput |
|---|---|---|---|---|---|
| Baseline Nginx   |  226µs | 315µs | 1732µs  | 2161µs  | 25.97k  |
| Http-Tunnel (Rust)  |  315µs | 562µs  |  1791µs |  2368µs | 19.53k  |
| Chisel (Golang)  | 949µs  | 1655µs  | 2798µs  | 4735µs  | 7.51k  |