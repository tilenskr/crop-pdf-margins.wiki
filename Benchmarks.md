# Benchmarks

## Histogram bounds extractor DPI experiments

We tested higher DPI values and parallelization for the histogram bounds extractor.
Results showed no meaningful performance gains from multi-threading, so we did not
merge the parallel implementation. The experimental work and timings are recorded
in issue #3 and branch https://github.com/tilenskr/crop-pdf-margins/tree/fix%2F3-increase-dpi-for-the-histogram-bound-extractor.

See: https://github.com/tilenskr/crop-pdf-margins/issues/3
