
=== docs\trace_runs.json ===
Source : not stated
Device : cpu | runs used: 9 (first run skipped as warm-up)

 # stage               category                 ms  share
 1 receive upload      Serving / I/O          0.02   0.0% 
 2 decode image        CPU preprocessing      8.33  11.4% #####
 3 letterbox resize    CPU preprocessing      1.24   1.7% #
 4 to tensor           CPU preprocessing      0.82   1.1% 
 5 host to device      Memory transfer        0.02   0.0% 
 6 model forward       Compute               60.99  83.4% #################################
 7 NMS                 Postprocessing         1.50   2.1% #
 8 rescale boxes       Postprocessing         0.15   0.2% 
 9 serialise response  Serving / I/O          0.03   0.0% 

Sum of stage times: 73.10 ms (recorded total 73.97 ms)

By category:
 Serving / I/O          0.05 ms   0.1% 
 CPU preprocessing     10.39 ms  14.2% ######
 Memory transfer        0.02 ms   0.0% 
 Compute               60.99 ms  83.4% #################################
 Postprocessing         1.65 ms   2.3% #

Largest stage: model forward (Compute), 60.99 ms = 83.4% of the measured time
PROFILE FIRST: model forward. Any saving in the largest stage has the largest possible effect.

Rules of thumb applied to this trace:
 - This ran on the CPU, so 'host to device' costs almost nothing. On a GPU machine it will not be zero, and the compute stage should shrink.
 - Compute is over half of the time. Faster precision (FP16, INT8), TensorRT and a GPU are the levers (Sessions 13 and 14).
 - Not measured here: time waiting in a queue and network time. They appear when a server such as Triton is added.

What if 'model forward' were faster? (other stages unchanged)
  2x faster ->   42.61 ms total, overall speed-up 1.72x
 10x faster ->   18.21 ms total, overall speed-up 4.01x
 free (0 ms) ->   12.11 ms total, overall speed-up 6.04x <- the limit

Throughput for one request at a time: 13.68 images per second
