# Session 8 CPU Trace Annotation

| # | Stage | CPU or GPU work | ms | Delay type | Answer key |
|---|---|---|---:|---|---|
| 1 | receive upload | CPU | 0.12 | Serving / I/O | 0.12 ms, serving |
| 2 | decode image | CPU | 36.67 | CPU preprocessing / data | 36.67 ms, data |
| 3 | letterbox resize | CPU | 4.17 | CPU preprocessing / data | 4.17 ms, data |
| 4 | to tensor | CPU | 7.50 | CPU preprocessing / data | 7.50 ms, data |
| 5 | host to device | CPU only | 0.05 | Memory transfer | 0.05 ms; no GPU copy, effectively zero |
| 6 | model forward | CPU | 315.15 | Compute | 315.15 ms, 71.9% |
| 7 | NMS | CPU | 70.59 | Postprocessing | 70.59 ms, 16.1% |
| 8 | rescale boxes | CPU | 2.81 | Postprocessing | 2.81 ms |
| 9 | serialise response | CPU | 1.52 | Serving / I/O | 1.52 ms, serving |

## Bottleneck map

- **Largest stage:** model forward, 315.15 ms.
- **Largest category:** Compute, 315.15 ms = 71.9%.
- **Profile first:** model forward, because it offers the largest possible single-stage saving.
- **Next stage:** NMS, 70.59 ms = 16.1%.
