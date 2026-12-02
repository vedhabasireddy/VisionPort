# Session 8 Economics Worksheet

| Machine | Price per hour (source, date) | Images per second | Images per hour | Images per price unit |
|---|---|---:|---:|---:|
| Measured instructor CPU laptop | n/a (owned) | 2.28 (measured sample, batch 1) | 8,208 | n/a |
| Local CPU repeated-run baseline | n/a (owned) | 13.68 (measured median basis) | 49,248 | n/a |
| GPU option 1 | Blank until a dated rental source is checked | Blank until local/GPU measurement | Blank | Blank |
| GPU option 2 | Blank until a dated rental source is checked | Blank until local/GPU measurement | Blank | Blank |
| GPU option 3 | Blank until a dated rental source is checked | Blank until local/GPU measurement | Blank | Blank |

## Formulas

- Images per second = 1000 / latency in milliseconds
- Images per hour = images per second x 3600
- Images per price unit = images per hour / price per hour

The local CPU throughput is based on the 73.10 ms median stage-sum from 9 live runs after warm-up,
not on the 246.60 ms first run. GPU and rental prices must not be invented.
