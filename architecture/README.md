# Lab architecture

![Architecture overview](sentinel-soc-architecture.png)

The visual represents the observed personal lab, not a production topology. Azure Arc provides connected-machine identity and management; the DCR configures collection and the workspace destination. Neither is an intermediary in the Syslog data path. AMA collects Linux authentication facilities at INFO and above, as configured; only visible settings were verified. The same workspace supports both detection rules and their health and incident records.

The incident-created automation rules apply only to the simulated privilege-grant analytics rule in the documented test. One adds a tag; the other invokes a Logic App to add triage guidance. The Defender portal is used for manual investigation and closure. Cost governance is a separate monitoring function, and power-off pauses the lab endpoint rather than guaranteeing all cloud charges cease.

- [Phase 1 setup](../docs/phase-01-environment-setup.md)
- [Scheduled detection](../docs/phase-02-scheduled-detection.md) and [NRT detection](../docs/phase-03-nrt-detection.md)
- [Automation configuration](../docs/phase-04-soar-validation.md)
- [Cost and shutdown check](../docs/phase-05-cost-governance.md)
- [Editable Graphviz source](sentinel-soc-architecture.dot)

To render with Graphviz: `dot -Tpng -Gdpi=160 sentinel-soc-architecture.dot -o sentinel-soc-architecture.png`.
