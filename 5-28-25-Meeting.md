# agenda

* Index schema subscription counters.
* Perf regression.
* Operational wiki page.
* Sharing memory with the engine. 
* 6/11 Seattle Working Session

# Minutes

* fix counters to remove subscription from overall global and move to per-index, Efran
* 30% perf reduction appears to be due to blocking CR. Zvi found lock contention/high context switch and is continuing to investigate 
* Yair to look into a google docs shared account. Ideally with slack integration.
* Yair believes that shared memory is going to be just targeted at solving this particular use-case. Yair will publish an RFC.
* Should Yana TLS PR get merged? No. Opening 1.0.1 to gather up bug fixes, etc.
* create a 1.1 release. Potential things for this release: Aggregation, Parser restructure
* Eran working on automatic ASAN checking for commits.
* FT.SEARCH OOM behavior is not aligned with rest of Valkey. Need to document OOM behavior. Separate discussion to understand the memory consumption issue to see if aligning this with Valkey makes sense.

There will be a working session hosted at AWS in Seattle on 6/11. Details will get worked on.


