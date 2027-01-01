---
name: quantum-hybrid-workflows-syntax
description: Use when editing, reviewing, or documenting this repository’s Q#/Azure hybrid-workflow syntax-validation consumer or its CI integration.
---

# Quantum hybrid workflow syntax consumer

Use this skill for `photon-atom-bot/quantum-hybrid-workflows-syntax`, an individual consumer of the owner's reusable `quantum-hybrid-workflows-syntax` validator. The README identifies the upstream source as `WINDOWS-AI-QUANTUM-AGENT/AZURE/hybrid/HybridWorkflows.qs` at commit `bf25df1e61db9e29b8a08de8ca78ecb061bc93a9`. Treat these as documented references, and confirm the repository's current files before changing them.

## Workflow

1. Read the repository README and inspect the relevant tracked file and its diff before editing. Distinguish the consumer integration from the upstream Q# workflow and reusable validator; do not assume this repository owns either.
2. Make the smallest change that fulfills the request. Preserve the documented upstream source and pin unless the request explicitly calls for changing them. The README says the caller is `workflow_dispatch`-restricted and describes `@main` as provisional pending the owner's release; verify the current configuration rather than treating that note as proof of present state.
3. Verify at the appropriate level: review the diff and perform syntax/static checks on changed documentation, workflow configuration, or Q# source. If the repository documents an available QDK syntax/load/compile check, use it only in an isolated project and report the exact command and result. Do not invent commands or imply checks ran when they did not.
4. Do not trigger remote Actions, dispatch workflows, submit work to Azure Quantum, execute quantum operations, or use a QPU/hardware as part of syntax validation. Ask for explicit authorization before any requested action with remote, cost, or hardware effects. For benchmark/performance requests, prefer static review or a low-cost plan; avoid expensive or hardware-affecting workloads unless explicitly authorized.
5. Report changed files, checks actually performed and their outcomes, plus any missing prerequisites or unresolved limitations. State clearly that syntax/static success does not establish runtime correctness, quantum results, or Azure/QPU/hardware validity.

## Scope

The README describes the QDK check as planned: load/compile the Q# file syntactically in isolation, without executing operations. It also notes that the modules still need to pass Actions after the suite's updated version is published. Do not represent that planned check, a passing Actions run, a working release reference, runtime behavior, or hardware validation as verified unless you obtain direct evidence for it during the task.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
