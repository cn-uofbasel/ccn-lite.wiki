## Introduction
We've started to redesign the content store (CS) on our [last hackathon](https://github.com/cn-uofbasel/ccn-lite/wiki/Hackathon---13th-July-2018). There are multiple reasons for redesigning the content store:

* allow to have multiple content stores at once, e.g. for specific prefixes or for long term storage (e.g. a sd-card)
* reduce the size of the global ``ccnl_relay_t`` struct
* allow to have different types of content store (a hash-map-based content store, a double linked-list, a statically memory-allocated content store (for iot devices), ...)

## Current status

## Development
Development currently takes place in Cenks fork of CCN-lite, to be precise in branch [cs_refactoring](https://github.com/cgundogan/ccn-lite/tree/cs_refactoring). The workflow is that you create a branch based on Cenks feature branch and do a PR once you complete a feature of the CS. As soon we are ready to integrate the redesigned CS into CCN-lite Cenk will open a PR to the (main) CCN-lite repository.