# Decentralized AI Inference on Nosana with Permanent Logs on Arweave

> **Status: work in progress.** This repository is an early, concept-stage submission for the
> [Decentralize AI Hackathon by HackerNoon](https://decentralizeai.tech/). Nothing here has been
> deployed to Nosana or Arweave yet. The job definition below is a starting example, not a tested result.

## Idea

Run a small open-weight LLM (for example Qwen2.5 7B or Llama 3.1 8B) on the Nosana decentralized GPU
network, and store the inference records (prompts, outputs, model name and version, timestamps, and a
hash of each request/response pair) permanently on Arweave.

Why this combination:

- **Decentralized compute (Nosana):** GPU inference runs on independent providers instead of a single
  centralized cloud.
- **Permanent storage (Arweave):** inference logs and model provenance records cannot be silently
  edited or taken down, which makes results easier to audit and reproduce.

## Planned architecture

```
            +---------------------------+
 client --> | Gateway / logger (small   |
            | script: hashes prompt &   |
            | output, adds metadata)    |
            +-------------+-------------+
                          |
          +---------------+----------------+
          |                                |
          v                                v
 +----------------------+        +------------------------+
 | Nosana GPU job       |        | Arweave (via a bundler |
 | Open-weight LLM      |        | such as Turbo)         |
 | served with Ollama   |        | Signed inference       |
 | or vLLM, OpenAI-     |        | records + manifest     |
 | compatible API       |        +------------------------+
 +----------------------+
```

Components:

1. **Inference job on Nosana.** A container running Ollama (or vLLM) with a small open-weight model and
   GPU enabled. See [`nosana/job-definition.example.json`](nosana/job-definition.example.json).
2. **Logger.** A small script that calls the model API, builds a JSON record
   `{prompt, output, model, model_digest, timestamp, sha256(prompt + output)}`, and queues it for upload.
3. **Permanent storage on Arweave.** The logger uploads records to Arweave through a bundler service,
   so each record gets a permanent transaction ID that can be cited later.

## Nosana job definition example

The format follows the official
[Nosana job definition schema](https://learn.nosana.com/deployments/jobs/job-definition/schema.html):
top-level `version` (`"0.1"`), `type` (`"container"`), optional `meta`, and an `ops` array where each
operation has `id`, `type` (`"container/run"`) and `args` (`image`, `cmd`, `gpu`, `expose`).

```json
{
  "version": "0.1",
  "type": "container",
  "meta": {
    "trigger": "cli"
  },
  "ops": [
    {
      "type": "container/run",
      "id": "ollama-server",
      "args": {
        "image": "docker.io/ollama/ollama:latest",
        "gpu": true,
        "expose": 11434
      }
    }
  ]
}
```

Notes:

- The official `ollama/ollama` image has entrypoint `/bin/ollama` and default command `serve`, so this
  job starts the Ollama API on port 11434. A small model such as `qwen2.5:7b` is then pulled through the
  Ollama API, and the logger sends prompts to it.
- Nosana deployments default to an "Infinite Strategy". For deployments, use the "Simple" strategy and
  stop idle instances to save credits.

## Roadmap

- [ ] Deploy the Ollama/Qwen job on Nosana and record latency and GPU type.
- [ ] Write the logger script (JSON records + SHA-256 hashes).
- [ ] Upload sample inference records to Arweave and link their transaction IDs in this README.
- [ ] Compare Ollama vs. vLLM on Nosana for a 7B-8B model.
- [ ] Publish a HackerNoon post documenting the build.

## Security

No secrets, API keys, or wallet keys are stored in this repository. Any keys used later will be kept
locally or in environment variables that are not committed.

## License

MIT
