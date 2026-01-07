# Benchmarking Guide

This guide covers the benchmark framework for performance testing Sentinel Log AI.

## Overview

The benchmark module provides tools for:
- Measuring ingestion throughput
- Profiling memory usage
- Testing at scale (1K to 1M logs)
- Collecting timing metrics

## Quick Start

```python
from sentinel_ml.benchmark import (
    BenchmarkSuite,
    BenchmarkConfig,
    FunctionBenchmark,
    generate_test_logs,
)

# Generate test data
logs = generate_test_logs(1000, seed=42)

# Create a benchmark
def process_logs():
    for log in logs:
        # Your processing logic
        pass

suite = BenchmarkSuite("ingestion_benchmark")
suite.add_function(process_logs, name="log_processing", iterations=10)

results = suite.run_all()
for result in results:
    print(f"{result.config.name}: {result.duration_seconds:.3f}s")
```

## Benchmark Components

### BenchmarkRunner

Base class for custom benchmarks using Template Method pattern:

```python
from sentinel_ml.benchmark import BenchmarkRunner, BenchmarkConfig

class MyBenchmark(BenchmarkRunner):
    def setup(self):
        # Initialize resources
        self.data = load_test_data()
    
    def run_iteration(self, iteration: int):
        # Code to benchmark
        process(self.data)
    
    def teardown(self):
        # Cleanup
        self.data = None

config = BenchmarkConfig(
    name="my_benchmark",
    iterations=10,
    warmup_iterations=3,
    collect_memory=True,
)

benchmark = MyBenchmark(config)
result = benchmark.execute()
```

### BenchmarkSuite

Run multiple benchmarks together:

```python
suite = BenchmarkSuite("performance_tests")

suite.add_function(func_a, name="operation_a", iterations=5)
suite.add_function(func_b, name="operation_b", iterations=5)

results = suite.run_all()
print(suite.get_summary())
```

### MetricsCollector

Collect timing and throughput metrics:

```python
from sentinel_ml.benchmark import MetricsCollector

collector = MetricsCollector(name="my_metrics")
collector.start()

# Time specific operations
with collector.time_operation("embedding"):
    embeddings = generate_embeddings(logs)

# Record throughput
throughput = collector.get_throughput("processing")
throughput.record(items=1000, bytes_count=1024*1024, duration=1.5)

collector.stop()
print(collector.to_dict())
```

## Memory Profiling

### MemoryProfiler

Track memory usage over time:

```python
from sentinel_ml.benchmark import MemoryProfiler

profiler = MemoryProfiler("memory_test")
profiler.set_baseline()

# Do work
data = load_large_dataset()
profiler.snapshot("after_load")

process(data)
profiler.snapshot("after_process")

print(profiler.get_summary())
# {'peak_rss_mb': 512.5, 'total_growth_mb': 128.3, ...}
```

### Context Manager

```python
from sentinel_ml.benchmark import profile_memory

with profile_memory("my_operation") as profiler:
    profiler.set_baseline()
    do_work()
    profiler.snapshot("done")

print(profiler.get_summary())
```

### Decorator

```python
from sentinel_ml.benchmark import memory_profile

@memory_profile
def memory_intensive_function():
    # This function's memory usage will be logged
    return large_computation()
```

## Dataset Generation

### Generate Test Logs

```python
from sentinel_ml.benchmark import generate_test_logs

# Quick generation
logs = generate_test_logs(1000, seed=42)

# Custom configuration
from sentinel_ml.benchmark import DatasetConfig, DatasetGenerator, LogPattern, LogLevel

config = DatasetConfig(
    name="production_sim",
    size=10000,
    patterns={
        LogPattern.HTTP_REQUEST: 0.5,
        LogPattern.DATABASE_QUERY: 0.3,
        LogPattern.ERROR_STACK: 0.2,
    },
    level_distribution={
        LogLevel.INFO: 0.6,
        LogLevel.WARNING: 0.25,
        LogLevel.ERROR: 0.15,
    },
    seed=42,
)

generator = DatasetGenerator(config)
logs = generator.generate_all()
```

### Scale Testing

```python
from sentinel_ml.benchmark import create_scale_datasets

configs = create_scale_datasets()
# Returns: small (1K), medium (10K), large (100K), xlarge (1M)

for name, config in configs.items():
    generator = DatasetGenerator(config)
    logs = generator.generate_all()
    print(f"{name}: {len(logs)} logs generated")
```

### Streaming Large Datasets

```python
# Memory-efficient generation for large datasets
config = DatasetConfig(name="huge", size=1000000, seed=42)
generator = DatasetGenerator(config)

with open("huge_dataset.jsonl", "w") as f:
    for log in generator.generate_iter(batch_size=10000):
        f.write(log.to_json_line() + "\n")
```

## Metrics Reference

### TimingMetrics

| Property | Description |
|----------|-------------|
| `count` | Number of samples |
| `mean` | Average duration |
| `median` | Median duration |
| `std_dev` | Standard deviation |
| `min_value` | Minimum duration |
| `max_value` | Maximum duration |
| `p50` | 50th percentile |
| `p95` | 95th percentile |
| `p99` | 99th percentile |

### ThroughputMetrics

| Property | Description |
|----------|-------------|
| `items_processed` | Total items |
| `bytes_processed` | Total bytes |
| `items_per_second` | Throughput rate |
| `mb_per_second` | MB/s rate |

### MemoryTracker

| Property | Description |
|----------|-------------|
| `peak_rss_mb` | Peak memory usage |
| `current_rss_mb` | Current memory |
| `snapshots` | All memory snapshots |

## Best Practices

1. **Use warmup iterations** to eliminate JIT/cache effects
2. **Set a seed** for reproducible benchmarks
3. **Run multiple iterations** for statistical significance
4. **Profile memory** to detect leaks
5. **Use streaming** for large datasets

## See Also

- [Troubleshooting](Troubleshooting)
- [Demo Walkthrough](Demo-Walkthrough)
- [Architecture Overview](Architecture-Overview)
