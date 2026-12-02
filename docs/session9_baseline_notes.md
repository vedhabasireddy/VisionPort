# VisionPort Session 9 Baseline

The PDF's supplied `baseline_report.csv` values are preserved as documented run results.
They are Colab/Tesla T4 results, not local Windows or CPU measurements.

## Summary

| Metric | Result |
|---|---:|
| Model / dataset | yolov8n.pt / IDD |
| Images / operations | 200 / 600 |
| Average latency | 19.62 ms |
| Median latency | 17.85 ms |
| P95 latency | 26.61 ms |
| Throughput | 48.38 images/sec |
| Process RAM | 1694.93 MB |
| GPU | Tesla T4 |
| Peak allocated / reserved GPU memory | 33.07 MB / 58.0 MB |

## Deliverables

- [19-cell Colab notebook](../VisionPort_Session9_Inference_Baseline.ipynb)
- [Baseline CSV](baseline_report.csv)

The notebook creates `predictions.json` for 200 last-round image records and copies both
result files to Google Drive in `VisionPort_Session9_Results`.

The notebook could not be run locally because this repository has no Google Drive mount,
IDD ZIP, or 200-image IDD benchmark directory. No accuracy metric can be calculated:
the supplied dataset view contains no annotation files.
