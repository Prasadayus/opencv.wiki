# OpenCV CI configuration

OpenCV pull requests are validated by GitHub Actions. Branch-specific workflows
in the [`opencv`](https://github.com/opencv/opencv) repository select the jobs,
while the reusable build and test workflows live in
[`opencv/ci-gha-workflow`](https://github.com/opencv/ci-gha-workflow).

## CI modes for pull requests

Pull requests use two validation modes. Fast CI is the default. Full CI can be
requested by applying the `ci:full` label.

| Mode | How it is selected | Purpose |
| --- | --- | --- |
| Fast | Automatically for a new pull request, a reopened pull request, or a new commit. The `ci:fast` label can also request a new fast run. | Gives early feedback using representative platforms plus jobs selected from the changed files. |
| Full | Apply the `ci:full` label. | Runs the complete platform and compatibility matrix before merge. |
| Full delta | Apply `ci:full` after fast CI has succeeded on the same commit. | Runs only the configurations not already covered by the successful fast run. |

If fast CI has not succeeded on the current commit, `ci:full` runs the complete
matrix instead of a delta. A successful run for an older commit is not reused.

### Fast CI coverage

The default fast run includes:

- Ubuntu 24.04 x86-64
- Windows x64
- Ubuntu 24.04 ARM64 Release
- Documentation checks
- Additional jobs selected from the changed files, as described below

The Linux and Windows fast jobs build and test the base OpenCV repository. They
do not repeat the compatibility build with `opencv_contrib`. Test execution
stops after the first failed test program so that a clear failure is reported
quickly.

### Jobs selected from changed files

Fast CI adds specialized jobs when a pull request changes the corresponding
area:

| Area | Relevant paths or labels | Additional jobs |
| --- | --- | --- |
| DNN | `modules/dnn/`, `category: dnn`, or `category: dnn (onnx)` | OpenVINO and CUDA |
| Android | `platforms/android/`, `modules/java/`, or `samples/android/` | Android |
| Apple | `platforms/ios/`, `platforms/osx/`, `modules/objc/`, `samples/swift/`, or `samples/ios/` | macOS ARM64, macOS x64, and iOS |
| RISC-V | A changed path containing `riscv` or `rvv`, case-insensitive | RISC-V with HAL enabled |

Renamed files are classified using both the old and new paths.

### Full CI and same-commit delta

A full run covers the complete matrix, including:

- Ubuntu 20.04, 22.04, 24.04, and 26.04
- Linux No-HAL and Alpine
- Windows x86, x64, and ARM64
- Ubuntu ARM64 Release and Debug
- OpenVINO and CUDA DNN configurations
- macOS ARM64, macOS x64, iOS, and Android
- Documentation checks
- RISC-V with HAL enabled and disabled
- Compatibility builds with `opencv_contrib`

When fast CI has already succeeded for the same head commit, the full run uses
that result and schedules only the missing configurations. For example, it does
not repeat the Ubuntu 24.04 base tests or Windows x64 base tests. It still runs
their `opencv_contrib` compatibility builds and the other Linux, Windows, and
specialized configurations that fast CI did not cover.

### Using the labels

1. Push the commit and let the default fast CI complete.
2. Fix any failures and push a new commit if necessary.
3. When the commit is ready for complete validation, apply `ci:full`.

The `ci:fast` and `ci:full` labels are temporary controls. The selected label is
removed after its workflow finishes. Pushing a new commit also removes either
label and starts again in fast mode. If both labels are present, `ci:full` takes
precedence.

Only a successful workflow run is eligible for same-commit reuse. A cancelled,
skipped, or failed fast run causes `ci:full` to execute the complete matrix.

## Workflow implementation

Mode selection is implemented by the branch-specific pull request workflows in
the `opencv/.github/workflows` directory. The reusable platform workflows and
test plans are maintained in
[`opencv/ci-gha-workflow`](https://github.com/opencv/ci-gha-workflow).
