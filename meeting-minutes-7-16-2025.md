* Working on TSAN and test failures for time-slice mutex. PR is up for fix to unit tests.
* TSAN is reporting an ordering violation in HNSWLib. Need to dig into this.
* Yair will look at #219 (functional failure). this needs to be retrofit to 1.0
* Reviewed the way that RDB Load and Backfill works in the current code. 
* AWS suggested that they will return with proposals for modifications in future meetings.
* Eran talked about changes to the Pytest Test Framework to support clusters and to support the CI process.
* Allen working on Timeout/Disconnection, needed the clustered test environment which is available now.

* Discussion for Valkey 9. Ideal feature list for Valkey 9 would include:
1. Want memory sharing
2. Need atomic slot migration support
3. Add aggregation
4. Multi database support
5. Need testing for hash-field expiration
6. Timeout

Do we need an RC? Will the bundle have an RC? Jacob will chase this. Also will provide a date for a 1.1 target.

