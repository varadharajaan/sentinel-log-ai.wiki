# Demo Walkthrough

Step-by-step demonstration of Sentinel Log AI capabilities.

## Prerequisites

```bash
# Install dependencies
make install

# Build Go agent
make build-go

# Verify installation
./bin/sentinel-log-ai --version
python -c "import sentinel_ml; print('Ready')"
```

## Step 1: Generate Demo Data

```python
from sentinel_ml.benchmark import generate_test_logs

# Generate 1000 sample logs
logs = generate_test_logs(1000, seed=42)

# Save to file
with open("demo_logs.jsonl", "w") as f:
    for log in logs:
        f.write(log.to_json_line() + "\n")

print(f"Generated {len(logs)} logs")
```

Or use the command line:

```bash
python -c "
from sentinel_ml.benchmark import generate_test_logs
logs = generate_test_logs(1000, seed=42)
with open('demo_logs.jsonl', 'w') as f:
    for log in logs:
        f.write(log.to_json_line() + '\n')
print('Done')
"
```

## Step 2: Start the ML Server

```bash
# Terminal 1
make run-ml

# Wait for: "Server started on port 50051"
```

## Step 3: Ingest Logs

```bash
# Terminal 2
./bin/sentinel-log-ai ingest demo_logs.jsonl

# With verbose output
./bin/sentinel-log-ai ingest demo_logs.jsonl -v
```

## Step 4: Analyze Patterns

```bash
# View top clusters
./bin/sentinel-log-ai analyze --top 5

# JSON output
./bin/sentinel-log-ai analyze --top 5 --format json

# Filter by time
./bin/sentinel-log-ai analyze --last 1h
```

Example output:
```
Cluster: cluster-001
  Size: 127 logs
  Representative: "GET /api/v1/users 200 45ms"
  Common Level: INFO
```

## Step 5: Detect Novelties

```bash
# Find novel patterns
./bin/sentinel-log-ai novel

# Custom threshold
./bin/sentinel-log-ai novel --threshold 0.8

# Continuous monitoring
./bin/sentinel-log-ai novel --follow
```

## Step 6: Get LLM Explanations

```bash
# Ensure Ollama is running
ollama serve &
ollama pull llama3.2

# Explain a cluster
./bin/sentinel-log-ai explain cluster-001

# Explain novel patterns
./bin/sentinel-log-ai explain --novel
```

## Custom Dataset Generation

### Error-Heavy Logs

```python
from sentinel_ml.benchmark import DatasetConfig, DatasetGenerator, LogLevel

config = DatasetConfig(
    name="errors",
    size=500,
    level_distribution={
        LogLevel.ERROR: 0.7,
        LogLevel.CRITICAL: 0.2,
        LogLevel.WARNING: 0.1,
    },
    seed=42,
)

generator = DatasetGenerator(config)
logs = generator.generate_all()

with open("error_logs.jsonl", "w") as f:
    for log in logs:
        f.write(log.to_json_line() + "\n")
```

### HTTP Traffic Simulation

```python
from sentinel_ml.benchmark import DatasetConfig, DatasetGenerator, LogPattern

config = DatasetConfig(
    name="http_traffic",
    size=5000,
    patterns={
        LogPattern.HTTP_REQUEST: 1.0,  # 100% HTTP requests
    },
    seed=42,
)

generator = DatasetGenerator(config)
logs = generator.generate_all()
```

### Database Activity

```python
config = DatasetConfig(
    name="db_activity",
    size=2000,
    patterns={
        LogPattern.DATABASE_QUERY: 0.8,
        LogPattern.ERROR_STACK: 0.2,
    },
    seed=42,
)
```

## Scale Testing

```python
from sentinel_ml.benchmark import create_scale_datasets, DatasetGenerator

configs = create_scale_datasets()

# Small: 1,000 logs
# Medium: 10,000 logs
# Large: 100,000 logs
# XLarge: 1,000,000 logs

for name, config in configs.items():
    print(f"Generating {name}: {config.size:,} logs")
    generator = DatasetGenerator(config)
    
    with open(f"scale_{name}.jsonl", "w") as f:
        for log in generator.generate_iter(batch_size=10000):
            f.write(log.to_json_line() + "\n")
```

## Benchmarking the Demo

```python
from sentinel_ml.benchmark import BenchmarkSuite, FunctionBenchmark, BenchmarkConfig

suite = BenchmarkSuite("demo_benchmark")

# Benchmark log generation
def generate_logs():
    from sentinel_ml.benchmark import generate_test_logs
    return generate_test_logs(1000, seed=42)

suite.add_function(generate_logs, name="generation", iterations=5)

# Run and report
results = suite.run_all()
summary = suite.get_summary()

print(f"Completed: {summary['completed']}/{summary['total_benchmarks']}")
for result in results:
    print(f"  {result.config.name}: {result.duration_seconds:.3f}s")
```

## Interpreting Results

### Cluster Output

```
Cluster: cluster-001
  Size: 127 logs
  Representative: "GET /api/v1/users 200 45ms - 192.168.1.100"
  Common Level: INFO
  Time Range: 10:00 - 11:30
```

**Interpretation**: Successful API requests with consistent response times.

### Novelty Output

```
Score: 0.89 (High)
Message: "DatabaseError: Connection pool exhausted"
Recommended: Check database connection pool configuration
```

**Interpretation**: Unusual error pattern requiring investigation.

### LLM Explanation

```
Pattern: Database Connection Errors
Severity: HIGH
Root Cause: Connection pool exhausted during peak traffic
Actions:
  1. Increase pool size
  2. Add query timeouts
  3. Implement retry logic
```

## Next Steps

1. Try with your own log files
2. Tune clustering parameters
3. Set up continuous monitoring
4. Integrate with alerting

## See Also

- [Quick Start](Quick-Start)
- [Benchmarking](Benchmarking)
- [Troubleshooting](Troubleshooting)
- [CLI Reference](CLI-UX)
