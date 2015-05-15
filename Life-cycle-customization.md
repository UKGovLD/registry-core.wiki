As described in the [Principles and concepts](https://github.com/UKGovLD/registry-core/wiki/Principles-and-concepts#status-and-life-cycle) section the visibility and behaviour of registered entries is governed by a status value. These status values are declared as SKOS concepts arranged in a hierarchy. The set of legal changes from one status value to another then form a life-cycle. 

A fixed backbone of status values is built into the system operation. However, additional status values can be defined along with life-cycle transitions between them.

The built in status values are:

    reg:statusNotAccepted         - corresponds to ISO 19135:2005 'notValid'
        reg:statusSubmitted       - corresponds to ISO 19135:(draft) 'submitted'
        reg:statusReserved        - flags a reserved entry, same semantics as statusSubmitted
        reg:statusInvalid         - corresponds to ISO 19135:(draft) 'invalid'
    reg:statusAccepted
        reg:statusValid           - corresponds to ISO 19135:2005 'valid'
        reg:statusDeprecated    
            reg:statusSuperseded  - corresponds to ISO 19135:2005 'superseded'
            reg:statusRetired     - corresponds to ISO 19135:2005 'retired'

## Default life-cycle customization

In the absence of any explicitly declared custom status values then the system will create two additional status entries - `experimental` and `stable`.

![default life-cycle](images/default-lifecycle.png)

The interpretation of these states is determined by their place in the value hierarchy as indicated `skos:broader` links (vertical black lines in the diagram). Both of these extra states are specializations of `valid` and so entries with these states will be shown as valid entries within the register listings. 

The life-cycle is indicated by declaring which status value can succeed a given value. This is declared using `reg:nextState`. These links (blue horizontal links on the diagram) mean that it is possible to move from `experimental` to `stable`, and it is possible to retire or supersede either status. It is always possible to move to `invalid` from any status.

The life-cycle also indicates that it is possible accept a `submitted` item into either status, it is not necessary to through an `experimental` phase before marking something as `stable`. Since the status `submitted` is builtin then these links are declared using `reg:priorState`.

## Customizing the life-cycle

A custom life-cycle can be created by creating and populating a system register `/system/lifecycle`. The presence of this register with a non-zero number of entries suppresses the default `experimental` and `stable`  states.

Each entry in the register should be an instance of `reg:Status` and should declare a `skos:broader` link to the appropriate member of the built-in hierarchy. For example:

```
<validation>
        a                 reg:Status ;
        rdfs:label        "validation" ;
        reg:nextState     "preoperational" ;
        reg:presentation  "warning" ;
        reg:priorState    "submitted" ;
        skos:broader      reg:statusAccepted .
```

The `rdfs:label` of the entry will be used for all display purposes.

The life-cycle transitions are declared using `reg:nextState` and `reg:priorState`. The values of these properties should be strings corresponding to the labels of the intended successor predecessor state. This mechanism is used in order to avoid some bootstrapping issues in referring to resources which don't yet exist.

The `reg:presentation` value is optional and is a hint to the user interface on how to present such values. In the default user interface templates provided by registry-config-base then these correspond to [bootstrap](http://getbootstrap.com/) label classes. In that case the legal values of `reg:presentation` are `default`, `warning`, `success` and `danger`.
