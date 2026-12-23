# refusal-lora

Does a LoRA adapter's projection onto a model's refusal direction predict how
much it changes refusal?

**Status:** `customer-support` and `magicoder` adapters indicated a negative result on Gemma2-2b-It, with `customer-support` having less refusal-direction ablation but causing significantly higher reduction in refusal behavior.

## Background

Arditi et al. found that refusal in chat models is largely controlled by a
single direction in the model's activations. This project asks whether that
direction can also tell us how much a LoRA adapter will change a model's
refusal behavior.

## Setup

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/jfrank03/refusal-lora.git
cd refusal-lora
uv sync
```

## Structure

- `configs/`: one config per experiment, covering the model, adapters, data,
  layer, and generation settings
- `src/`: experiment code
- `notebooks/`: exploration and plots
- `data/`, `results/`: generated locally, not tracked in git

## Reference

Arditi et al. (2024), [Refusal in Language Models Is Mediated by a Single
Direction](https://arxiv.org/abs/2406.11717).

## License

[MIT](LICENSE)
