# Benchmarks and reporting template

The figures below are engineering observations from Android sessions, not a universal benchmark.

| Scenario | Frames | Output | Notes |
| --- | ---: | ---: | --- |
| Long-session stress | 80 | about 1440×103301 | streaming path and bounded retry exercised |
| Real capture sample | 32 | about 1440×25502 | accepted seams measured around 96–98% block consensus |

When publishing a new result, report:

```text
device / OS / density:
frame count and frame dimensions:
content insets:
overlap search range and step schedule:
candidate limit:
visual / consensus / seam thresholds:
accepted, rejected, and manual seams:
output dimensions and artifact hash:
```

Do not compare two runs unless the capture content, scale, encoding, and threshold configuration are recorded.
