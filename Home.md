# Registry core

Welcome. This repository is the primary base for UKGovLD registry implementations.

This work is based upon an earlier proof of concept which can be found in ukl-registry-poc. 

This work is run under the auspices of the [UKGovLD](http://data.gov.uk/linked-data/UKGovLD) delivery team. See also [[Project Governance]].

## Principles and design

For details on the design of the registry including the web API and the security model then see  [ukl-registry-poc-wiki](https://github.com/UKGovLD/ukl-registry-poc/wiki)

## Deployment and operation

**N.B.** The directory layout and deployment machinery is under revision. The following links may be out of date and will be updated when the changes have settled:

   * [[Build]]
   * [[Installation]]
   * [[Configuration]]
   * [[Operation]]

## Changes

### Completed
   * move to FHS compliant file layout
   * move deployment, UI and bootstrap to per-deployment repositories

### Planned
   * refactor StoreAPI to simplify and enable reuse of separate functions (e.g. versioning)
   * improved base UI
   * additional backup and replay support
   * ? notifications and message bus
   * improved edit forms (required/optional marker, guidance for forward code, drop downs, add human readable prop ...)