# CAKE Agent — My Contributions

**Janet Chang Nok Yan · AI engineering · Agent tooling · Ascend NPU**

I contributed to CAKE's collaborative kernel-evolution tooling, with work on **SIMT kernel generation** and **skill-execution tracing**. This repository documents my contribution scope and links to the public upstream project.

[Public CANNBot repository](https://gitcode.com/cann/cannbot) · [CAKE plugin](https://gitcode.com/cann/cannbot/tree/master/plugins-community/collaborative-agent-kernel-evolution) · [My portfolio](https://janetcny.github.io/academic-portfolio/)

## Open the CAKE agent

**[View the CAKE agent plugin in CANNBot](https://gitcode.com/cann/cannbot/tree/master/plugins-community/collaborative-agent-kernel-evolution)**

This is the upstream plugin containing the collaborative kernel-evolution agent. Start here for its source, README, and usage instructions.

## My contributions

### SIMT kernel generation — `simt-codegen`

**Problem:** Generating NPU kernels requires more than producing source code: the agent needs an execution-model-specific workflow that connects operator semantics, implementation, compilation, and evaluation.

**My contribution:** Contributed the SIMT code-generation workflow for Ascend 950PR and its integration into CAKE's agent and routing infrastructure. The work covers pure SIMT, SIMT vector functions, and hybrid SIMT/SIMD generation paths, with supporting references and worked operator examples.

**Engineering focus:** Hardware-aware agent workflows, generation-route selection, and connecting generated implementations to build and evaluation steps.

### Agent observability — `skill-trace`

**Problem:** Incomplete skill-use records make it difficult to reconstruct which workflow steps an agent actually used or to review a run consistently.

**My contribution:** Enhanced skill tracing with explicit start/end recording guidance, a session-log scan for missing skill-use records, and skill-usage statistics in review reports.

**Engineering focus:** Execution trace completeness, missing-record detection, and reviewable agent behavior. This describes my improvements to the component rather than claiming sole authorship of the entire tracing system.

## Project lineage and attribution

The work originated in the private CAKE-math project. The CAKE plugin was subsequently migrated through `cann/cannbot-skills` into `cann/cannbot`, under:

```text
plugins-community/collaborative-agent-kernel-evolution/
```

The public [CANNBot migration PR #15](https://gitcode.com/cann/cannbot/pull/15) records the plugin import from `cannbot-skills`. The [upstream skills changelog](https://gitcode.com/cann/cannbot-skills/blob/master/CHANGELOG.md) records removal of the earlier copy after migration.

Those migration records establish the plugin's lineage; they are not a complete record of individual authorship. My contribution scope is described above. Migration and subsequent maintenance were performed by other contributors, and the current public implementation may differ from the original work.

## Read the implementation

Start with the [public CAKE plugin directory](https://gitcode.com/cann/cannbot/tree/master/plugins-community/collaborative-agent-kernel-evolution) and its README. Within the plugin, look for `simt-codegen` and `skill-trace`; upstream may reorganize these components over time. Installation, supported environments, and current behavior are maintained upstream.

This is a personal contribution showcase, not an official CANNBot repository or a source-code mirror. It contains no private source code, credentials, internal logs, or private PR excerpts. Upstream code retains its own licenses and notices. No benchmark speedup or independent reproduction claim is made here.

## About me

I am interested in AI engineering roles involving agent systems, evaluation, observability, and hardware-aware development tooling.

[GitHub: @janetcny](https://github.com/janetcny) · [Portfolio](https://janetcny.github.io/academic-portfolio/)
