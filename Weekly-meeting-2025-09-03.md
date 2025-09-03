# Agenda

* Shared memory update
  * @yairgott working with core on path for 9.0
* Atomic slot migration integration
  * @murphyjacob4 to schedule a dedicated session
* Update on a patch release for 9.0, what fixes need to be retro fit?
  * Moved most of 1.1.0 items to 1.2.0, 1.1.0 now contains just the needed changes for 9.0 and important bug fixes
  * @zvi-code to look through 9.0 changelog and evaluate if other work items may be needed
* Update on handling FT.INFO command extensibility and backward compatibility
  * Need to make a major decision on this one - there is a trade-off between semantic and syntactical
* Discussion on symbol collision between JSON and Search
  * Need to hide unnecessary symbols - is there a way to get debug symbols without exposing them all globally?
  * @zvi-code to file an issue
