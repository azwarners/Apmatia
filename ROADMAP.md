# Apmatia — Living roadmap

**Reviewed:** 2026-12-06. Directional snapshot, not a delivery promise or authorization to execute. GitHub issues track actionable work; newer approved decisions supersede older proposals. Verify branch and implementation evidence before claiming completion.

## Responsibility

Model-independent agent identity, configuration, commissioning and authorization. Public prompt-only starter profiles and private clones; Ysparr provides chat transport, Redless executes delegated tasks, Sidecaravan owns memory content. Reusable persona/skill definitions may be supplied by ARFD.

## Current state

Starter catalog and public agent discovery are implemented; private identity integration has supporting Ysparr work, but complete assigned-tool invocation through ordinary chat remains unverified (#31).

## Next direction

Prioritize end-to-end authorized tool calls (#31), private memory (#29), private discovery (#13) and asynchronous Redless delegation (#12). Expand starter catalog and lifecycle controls separately. Do not embed a general executor or memory store.

## Open issue references

- [#31 — P0: Enable end-to-end tool calls for cloned Apmatia agents through Ysparr chat](https://github.com/azwarners/Apmatia/issues/31)
- [#30 — Use compact '- starter' names for bundled starter agents](https://github.com/azwarners/Apmatia/issues/30)
- [#29 — Give authorized private agents Sidecaravan save and recall capabilities](https://github.com/azwarners/Apmatia/issues/29)
- [#28 — StudioAI starters: Research and Development Lab (4 agents)](https://github.com/azwarners/Apmatia/issues/28)
- [#27 — StudioAI starters: Legal, Finance, and Marketing (5 agents)](https://github.com/azwarners/Apmatia/issues/27)
- [#26 — StudioAI starters: Executive Operations and Human Resources (4 agents)](https://github.com/azwarners/Apmatia/issues/26)
- [#25 — StudioAI starters: Visual Storytelling and Narrative Audio (3 agents)](https://github.com/azwarners/Apmatia/issues/25)
- [#24 — StudioAI starters: Editing, UX Writing, and Creative Coordination (4 agents)](https://github.com/azwarners/Apmatia/issues/24)
- [#23 — StudioAI starters: Worldbuilding, Characters, and Dialogue (4 agents)](https://github.com/azwarners/Apmatia/issues/23)
- [#22 — StudioAI starters: Fiction Writing and Story Leadership (5 agents)](https://github.com/azwarners/Apmatia/issues/22)
- [#21 — StudioAI starters: Information Security leadership and secure development (2 agents)](https://github.com/azwarners/Apmatia/issues/21)
- [#20 — StudioAI starters: Quality, Planning, and Documentation (3 agents)](https://github.com/azwarners/Apmatia/issues/20)
- [#19 — StudioAI starters: Engineering, AI/ML, Git, and Reliability (8 agents)](https://github.com/azwarners/Apmatia/issues/19)
- [#18 — Revoke public starters and suspend known descendants safely](https://github.com/azwarners/Apmatia/issues/18)
- [#17 — Preview and retire public starters without affecting user clones](https://github.com/azwarners/Apmatia/issues/17)
- [#16 — Track public starter clone ancestry without changing clone behavior](https://github.com/azwarners/Apmatia/issues/16)
- [#15 — Authorize Apmatia administrators to manage the public starter catalog](https://github.com/azwarners/Apmatia/issues/15)
- [#13 — Expose owner-authorized Apmatia agents through Ysparr user keys](https://github.com/azwarners/Apmatia/issues/13)
- [#12 — Provide asynchronous Redless task delegation for all authorized Apmatia agents](https://github.com/azwarners/Apmatia/issues/12)
- [#9 — Extract shared agent alarms into Ladcemas with a safe schedule migration](https://github.com/azwarners/Apmatia/issues/9)
- [#8 — Phase 6A: Expose Apmatia agents through an OpenAI-compatible model interface](https://github.com/azwarners/Apmatia/issues/8)
- [#7 — Phase 6: Repair tests, docs, and project identity](https://github.com/azwarners/Apmatia/issues/7)
- [#6 — Phase 5: Collapse model selection into agent configuration](https://github.com/azwarners/Apmatia/issues/6)
- [#5 — Phase 4: Extract productivity tools and bind shared Sidecaravan capabilities](https://github.com/azwarners/Apmatia/issues/5)
- [#1 — Apmatia Realignment Blueprint](https://github.com/azwarners/Apmatia/issues/1)

## Maintenance

Update this overview when ownership, implementation status or direction changes. Keep the README concise, preserve detailed design documents, and mark superseded plans rather than silently treating them as current.
