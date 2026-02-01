# embed-bench

Benchmarking embedding models for semantic retrieval tasks. Compares latency, recall@k, and cost across providers.

## Models tested

| Provider | Model | Dims | Notes |
|----------|-------|------|-------|
| OpenAI | text-embedding-3-small | 1536 | Best cost/quality tradeoff |
| OpenAI | text-embedding-3-large | 3072 | Marginal gains over small |
| Cohere | embed-v3 | 1024 | Good multilingual perf |
| Voyage | voyage-large-2 | 1536 | Strongest on code retrieval |
| Local | bge-large-en-v1.5 | 1024 | ONNX, ~4ms/query on M2 |

## Running

```bash
# Set API keys in .env
cp .env.example .env

# Run full benchmark suite
python run_bench.py --dataset msmarco-dev --models all --k 10 20 50

# Quick single-model test
python run_bench.py --dataset msmarco-dev --models openai-small --k 10
```

## Results

Results are dumped to esults/ as JSON + a summary markdown table. See esults/2025-01-15.md for latest.

**TL;DR**: For most retrieval tasks, 	ext-embedding-3-small is hard to beat on cost. Voyage pulls ahead on code. BGE is surprisingly close when latency matters more than marginal recall.

## License

MIT
