# Kernel source and memory checks

Apply the [source and memory analysis rules](https://github.com/oxtech-ember/EmberBSD/blob/main/CONTRIBUTING.md#source-and-memory-analysis).
Valgrind cannot check a running kernel directly.
Use user-space tests of actual kernel source for applicable memory checks.
Report those tests as bounded user-space checks of kernel source.
