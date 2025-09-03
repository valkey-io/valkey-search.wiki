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

# Decisions
* <h2 id="info_compatibility">Guidance for valkey-search info fields</h2>
The core principle for compatibility between Valkey-search and RediSearch is to prioritize clear and accurate information over a one-to-one duplication of every field. The following applies to both the search module INFO section and the FT.INFO response fields:
1. <b>Valkey-search info fields may differ from Redisearch:</b> valkey-search may provide fields which are not available in Redisearch and vise-versa.
2. <b>Do not use placeholder fields with dummy values</b>: Mimicking RediSearch's output by including placeholder fields with fake values is a bad practice. It can lead to confusion and make it difficult to monitor the system accurately, creating potential issues for observability and debugging.
3. <b>Use the same field names for the same metrics:</b> For any metric that is identical in both valkey-search and RediSearch, the field name should be the same.
