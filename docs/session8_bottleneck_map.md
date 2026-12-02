# VisionPort Session 8 Bottleneck Map

## 1. Stage table

The nine stages are classified as: decode, letterbox resize and tensor conversion as CPU preprocessing;
model forward as compute; NMS and rescale as postprocessing; receive and serialisation as serving/I/O;
and host-to-device as memory transfer.

## 2. Category totals

- Compute: 315.15 ms = 71.9%
- Postprocessing: 73.40 ms = 16.7%
- CPU preprocessing: 48.34 ms = 11.0%
- Serving / I/O: 1.64 ms = 0.4%
- Memory transfer: 0.05 ms = approximately 0%

## 3. Profile first

Profile **model forward** first. It is the largest stage and therefore offers the largest possible
single-stage saving. NMS is the next largest stage at 70.59 ms (16.1%), but it is not the first
target because model forward is about 4.47 times larger.

## 4. Limits and caveats

- This is the instructor-measured CPU sample: 438.76 ms recorded total.
- It is a single run and includes warm-up.
- Host-to-device is not representative of a GPU.
- Queue waiting and network time are not measured.
- A 10x faster model would reduce the measured CPU total from 438.58 ms to 154.94 ms, only
  2.83x overall, because unchanged preprocessing and postprocessing remain.
- The illustrative GPU example moves the category share from 71.9% compute to 46.3% compute,
  while CPU preprocessing rises from 11.0% to 39.2%. It is not measured GPU performance.

## Local repeated-run measurement

Ten requests were sent to this machine's `/trace` endpoint with the bundled Ultralytics bus JPEG.
The first run was 246.60 ms and included warm-up. The remaining nine requests had a median
recorded total of 73.97 ms (min 59.21 ms, max 82.96 ms). Median model forward was 60.99 ms,
or 83.4% of the 73.10 ms median stage sum. This is a real local CPU baseline, but is different
from the instructor sample.
