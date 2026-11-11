[Wiki home](https://github.com/ckcameron/kagi-object-store/wiki)

## Model the installation

`kagi-config` takes a YAML topology or prompts for one. Quick mode fills defaults for networking, NVMe, and mount paths. Use full mode or edit the YAML when the proposed installation has distinct disk classes, correlated site/rack failures, or multiple network paths.

A fixed input and seed make placement repeatable. The planner evaluates failure-domain tolerance before ranking feasible erasure geometries and placement salts. Its loss estimates depend on the failure and repair assumptions and the trial budget. Zero observed losses leave the estimate unresolved. Keep the configuration, seed, trial settings, and report together when comparing plans.

Use periodic checkpoints for long runs and resume with the same configuration and options. The [planner guide](https://github.com/ckcameron/kagi-object-store/blob/main/docs/MONTECARLO.md) explains the wizard, simulation output, and resume workflow.

## Apply SysML constraints

The [architecture model](https://github.com/ckcameron/kagi-object-store/blob/main/models/sysml/architecture.sysml) records the logical system, topology minimums, and protection family. The [traceability map](https://github.com/ckcameron/kagi-object-store/blob/main/models/sysml/traceability.json) connects requirements to implementation and evidence. A pinned checker validates model syntax in CI. The interchange validator and adapter use a versioned JSON Schema contract.

1. Check the model and generate a revision-tagged interchange document.
2. Apply the interchange to an existing topology YAML file. The adapter preserves topology and seed geometry and enables search for the model's protection family.
3. Run `kagi-config` on the resulting topology and review feasibility, geometry, and loss estimates.

The [SysML workflow](https://github.com/ckcameron/kagi-object-store/blob/main/docs/SYSML.md) has exact commands and tool versions. The model expresses requirements and constraints. The planner computes the deployment result.
