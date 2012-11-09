=== ISO 19135: Geographic information — Procedures for item registration

Procedures are described as a workflow and not necessarily designed for automation.

==== Life cycle

* //addition// - add an item to a register (c.f. ebXML where there is an explicit separate of submission from approval)
* //clarification// - update which does not materially affect the meaning of the item
* //supersession// - an update which does affect the semantics, results in new item and old one is marked as superseded and linked to the replacement
* //retirement// - no longer useful and marked as retired but retained in the registry 

The process of approval is recorded separately from the item itself (RE_ProposalManagementInformation) so something only enters the register when it has been approved. The same management process and information records applies amendments (at least supersession and retirement).

In contrast ebXML has a single lifecycle for an item so that a submitted but not approved item is visible in the registry in the same way.

For UKL the approval process will be separated but the registry itself should support sufficient life-cycle stages to enable pre-approval submissions to be visible if desired.

