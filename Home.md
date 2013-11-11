# Registry core

Welcome. This repository is the primary base for UKGovLD registry pilot implementations.

It is a manual fork of the proof of concept implementation, ukl-registry-poc. 

This work is run under the auspices of the [UKGovLD](http://data.gov.uk/linked-data/UKGovLD) delivery team. See also [[Project Governance]].

## Principles and design

For details on the design of the registry including the web API and the security model then see  [ukl-registry-poc-wiki](https://github.com/UKGovLD/ukl-registry-poc/wiki)

## Deployment and operation

**N.B.** The directory layout and deployment machinery is under revision. The following links are out of date and will be updated when the changes have settled:

   * [[Installation]]
   * [[Configuration]]
   * [[Operation]]

## Changes

### Planned

   * move to FHS compliant file layout
   * move deployment, UI and bootstrap to per-deployment repositories
   * refactor StoreAPI to simplfy and enable reuse of separate functions (e.g. versioning)

