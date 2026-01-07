# Troubleshooting

Common issues and solutions for Sentinel Log AI.

## Installation Issues

### Python Dependencies Fail

**Problem**: pip install fails with compilation errors.

**Solution**:
```bash
# Install build dependencies
# Ubuntu/Debian
sudo apt-get install python3-dev build-essential

# macOS
xcode-select --install

# Use virtual environment
python -m venv venv
source venv/bin/activate
pip install -e .
```

### Go Build Fails

**Problem**: `make build-go` fails.

**Solution**:
```bash
# Ensure Go 1.22+
go version

# Update dependencies
go mod tidy
go mod download

# Clear cache if needed
go clean -modcache
```

## Connection Issues

### gRPC Connection Refused

**Problem**: Agent cannot connect to ML server.

**Solution**:
1. Ensure ML server is running: `make run-ml`
2. Check port: `lsof -i :50051` (Linux/macOS) or `netstat -an | findstr 50051` (Windows)
3. Verify firewall settings

### Connection Timeout

**Problem**: Operations timeout.

**Solution**:
```yaml
# Increase timeout in config
grpc:
  timeout_seconds: 60
  connect_timeout_seconds: 10
```

## Performance Issues

### Slow Ingestion

**Problem**: Log processing slower than expected.

**Solution**:
```yaml
# Increase batch size
batch:
  size: 200
  flush_timeout: 2s
```

```bash
# Monitor metrics
sentinel-log-ai ingest /var/log/app.log --metrics
```

### High CPU Usage

**Problem**: CPU spikes during processing.

**Solution**:
```yaml
# Reduce embedding batch size
embedding:
  batch_size: 16
  device: cpu
```

## Memory Issues

### Out of Memory (OOM)

**Problem**: Process killed due to memory exhaustion.

**Solution**:
```yaml
# Reduce batch sizes
batch:
  size: 50
embedding:
  batch_size: 8
vectorstore:
  max_vectors: 100000
```

Use streaming mode:
```bash
sentinel-log-ai ingest --stream /var/log/large.log
```

### Memory Leak Detection

**Problem**: Memory grows continuously.

**Solution**:
```python
from sentinel_ml.benchmark import MemoryProfiler

profiler = MemoryProfiler("leak_test")
profiler.set_baseline()

for i in range(100):
    process_logs()
    profiler.snapshot(f"iteration_{i}")

print(profiler.get_summary())
```

## Parsing Issues

### Unknown Log Format

**Problem**: Logs not parsed correctly.

**Solution**:
```bash
# Check format detection
sentinel-log-ai parse --debug /var/log/app.log

# Specify format explicitly
sentinel-log-ai ingest --format json /var/log/app.log
```

### Timestamp Errors

**Problem**: Timestamps not extracted.

**Solution**:
```yaml
parser:
  timestamp_formats:
    - "%Y-%m-%d %H:%M:%S"
    - "%d/%b/%Y:%H:%M:%S %z"
```

## ML Engine Issues

### Model Loading Fails

**Problem**: Embedding model won't load.

**Solution**:
```bash
# Download model manually
python -c "from sentence_transformers import SentenceTransformer; SentenceTransformer('all-MiniLM-L6-v2')"
```

Or use local path:
```yaml
embedding:
  model_name: /path/to/local/model
```

### FAISS Index Errors

**Problem**: Vector store operations fail.

**Solution**:
```python
# Rebuild index
vectorstore.rebuild_index()

# Clear corrupted index
import shutil
shutil.rmtree('.sentinel/vectorstore')
```

### Clustering Produces No Results

**Problem**: HDBSCAN returns no clusters.

**Solution**:
```yaml
# Adjust parameters
clustering:
  min_cluster_size: 3
  min_samples: 2
```

Need more logs for meaningful clustering.

## LLM Issues

### Ollama Connection Failed

**Problem**: Cannot connect to Ollama.

**Solution**:
```bash
# Start Ollama
ollama serve

# Check status
curl http://localhost:11434/api/tags

# Pull model
ollama pull llama3.2
```

### LLM Timeout

**Problem**: LLM requests timeout.

**Solution**:
```yaml
llm:
  timeout_seconds: 120
  model: phi3  # Use smaller model
```

## Debugging

### Enable Debug Logging

```yaml
logging:
  level: DEBUG
  format: json
```

Or via environment:
```bash
export SENTINEL_ML_LOGGING__LEVEL=DEBUG
```

### View JSONL Logs

```bash
# Pretty print
cat logs/sentinel-ml.jsonl | jq

# Filter errors
cat logs/sentinel-ml.jsonl | jq 'select(.level == "error")'
```

### Profile Performance

```python
from sentinel_ml.benchmark import BenchmarkConfig, FunctionBenchmark

config = BenchmarkConfig(name="debug", iterations=5, collect_memory=True)

def my_operation():
    # Your code here
    pass

benchmark = FunctionBenchmark(my_operation, config)
result = benchmark.execute()
print(result.to_dict())
```

## Getting Help

1. Check [GitHub Issues](https://github.com/varadharajaan/sentinel-log-ai/issues)
2. Review [FAQ](FAQ)
3. Create a new issue with:
   - Python/Go version
   - OS version
   - Full error message
   - Reproduction steps
   - Configuration (sanitized)

## See Also

- [FAQ](FAQ)
- [Configuration Reference](Configuration-Reference)
- [Benchmarking](Benchmarking)
