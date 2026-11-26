# Examples

| Path | What | Status |
|---|---|---|
| [`slurm/train_adapter.sbatch`](slurm/train_adapter.sbatch) | adapter fine-tune of the released model on one 8-GPU node; generate the real launcher with `itf train --cluster slurm --launch` | unverified (multi-GPU training is not yet verified end to end) |
| [`notebooks/colab_core_adapter.ipynb`](notebooks/colab_core_adapter.ipynb) | Colab adapter-only notebook (clones this repository, pinned model from `MODEL_PINS`) | executed headlessly on one H100 (20 steps, eval, adapter export) before the latest revision; this revision not yet re-executed; not run on Colab or a 24 GB GPU |
| [`../recipes/`](../recipes/) | data recipes for `itdb` (Core, long-form review) | `short_clips_core` verified on real data, see the root README |
| [`../docker/`](../docker/) | Dockerfile templates (data builder, fine-tuning toolkit) | unverified templates; base digests are release-time inputs |
