Based on `regtest/aports`, which is a big shell workload:

- Is there another `xz` backdoor lurking in the workload ?
  - Can we add always-on runtime instrumentation?
- Shell is slow, so can we use the "spaces" to run telemetry / always-on profiling?
  - how often is shell invoked in the Alpine Linux build?
  - which shell features are used?
- How to visualize shell traces?
- Can the Alpine Linux build with `abuild` be parallelized and distributed?
  - something like Bazel or Nix?

