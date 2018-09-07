## Introduction
We've started to redesign the content store on our [last hackathon](https://github.com/cn-uofbasel/ccn-lite/wiki/Hackathon---13th-July-2018). There are multiple reasons for redesigning the content store:

* allow to have multiple content stores at once, e.g. for specific prefixes or for long term storage (e.g. a sd-card)
* reduce the size of the global ``ccnl_relay_t`` struct
* allow to have different types of content store (a hash-map-based content store, a double linked-list, a statically memory-allocated content store (for iot devices), ...)

## Current status