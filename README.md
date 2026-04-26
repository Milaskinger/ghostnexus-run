# ghostnexus-run

**GitHub Action — Run Python scripts on EU GPU cloud from your CI pipeline.**

Dispatch a job to [GhostNexus](https://ghostnexus.net), stream logs back to GitHub Actions, and get cost/duration as outputs.

## Quick Start

```yaml
- name: Run GPU job
  uses: Milaskinger/ghostnexus-run@v1
  with:
    api-key: ${{ secrets.GHOSTNEXUS_API_KEY }}
    script-path: train.py
    task-name: resnet-train
    timeout-minutes: 30
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | ✅ | — | GhostNexus API key (use `secrets.GHOSTNEXUS_API_KEY`) |
| `task-name` | — | `ci-job` | Job name shown in dashboard |
| `script` | one of these | — | Inline Python code to run |
| `script-path` | one of these | — | Path to `.py` file in your repo |
| `timeout-minutes` | — | `30` | Max minutes to wait |
| `api-url` | — | `https://ghostnexus.net` | Override for self-hosted |

## Outputs

| Output | Description |
|---|---|
| `job-id` | GhostNexus job UUID |
| `status` | `success` or `failed` |
| `cost-credits` | Credits consumed (USD) |
| `duration-seconds` | Actual GPU runtime |

## Examples

### Run a training script

```yaml
jobs:
  train:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Fine-tune on GhostNexus GPU
        id: gpu
        uses: Milaskinger/ghostnexus-run@v1
        with:
          api-key: ${{ secrets.GHOSTNEXUS_API_KEY }}
          script-path: train_qlora.py
          task-name: llama3-qlora-${{ github.sha }}
          timeout-minutes: 60

      - name: Report cost
        run: echo "Training cost ${{ steps.gpu.outputs.cost-credits }} USD in ${{ steps.gpu.outputs.duration-seconds }}s"
```

### Run inline code (GPU health check)

```yaml
- uses: Milaskinger/ghostnexus-run@v1
  with:
    api-key: ${{ secrets.GHOSTNEXUS_API_KEY }}
    task-name: gpu-check
    script: |
      import torch
      print(f"GPU: {torch.cuda.get_device_name(0)}")
      print(f"VRAM: {torch.cuda.get_device_properties(0).total_memory / 1e9:.1f} GB")
```

## Getting an API Key

1. Sign up at [ghostnexus.net](https://ghostnexus.net) — $15 free credits with code `WELCOME15`
2. Go to Dashboard → Settings → Copy API key
3. Add it to your repo: Settings → Secrets → `GHOSTNEXUS_API_KEY`

## Pricing

Pay per second of GPU time. No per-hour minimum. RTX 4090 from $0.50/hr.

[View full pricing →](https://ghostnexus.net/pricing)

---

MIT License · [ghostnexus.net](https://ghostnexus.net) · [contact@ghostnexus.net](mailto:contact@ghostnexus.net)
