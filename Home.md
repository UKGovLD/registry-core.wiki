# Registry core

Welcome. This repository is the primary base for UKGovLD registry implementations.

This work is based upon an earlier proof of concept which can be found in ukl-registry-poc. 

This work is run under the auspices of the [UKGovLD](http://data.gov.uk/linked-data/UKGovLD) delivery team. See also [[Project Governance]].

## Principles and design

These pages describe the principles, design and api for the registry service. They are not structured as formal specification documents. All embedded RDF examples are given using [Turtle](http://www.w3.org/TR/turtle/) syntax.

* [[Principles and Concepts]]
* Registry vocabulary [[doc](http://www.epimorphics.com/public/vocabulary/Registry.html)] [[diagram](https://github.com/der/ukl-registry-poc/wiki/images/registry-diagram.png)] [[src](https://github.com/der/ukl-registry-poc/blob/master/src/main/vocabs/registryVocab.ttl)]
* [[API]]
* [[Conceptual architecture]]
* [[Security model]]
* [[Extensions]]
* [[FAQ]]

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