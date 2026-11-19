# Examples

| Path | What | Status |
|---|---|---|
| [`slurm/train_adapter.sbatch`](slurm/train_adapter.sbatch) | adapter fine-tune of the released model on one 8-GPU node; generate the real launcher with `itf train --cluster slurm --launch` | unverified |
| [`notebooks/colab_core_adapter.ipynb`](notebooks/colab_core_adapter.ipynb) | Colab adapter-only template (installs from this repository) | unverified template |
| [`../recipes/`](../recipes/) | data recipes for `itdb` (Core, Flex, long-form review) | `short_clips_core` verified on real data, see the root README |
| [`../docker/`](../docker/) | Dockerfile templates (data builder, fine-tuning toolkit) | unverified templates; base digests are release-time inputs |
