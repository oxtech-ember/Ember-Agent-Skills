# Board source and memory checks

Apply the [source and memory analysis rules](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#source-and-memory-analysis).
Valgrind cannot check kernel code or device DMA directly.
Use suitable user-space contracts and target kernel diagnostics.
