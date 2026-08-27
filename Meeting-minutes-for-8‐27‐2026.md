Project board updated with release plans.

RFC for multi-language support. It has differences between Redisearch and what's being implemented now: https://github.com/valkey-io/valkey-search/pull/1279. The PR is https://github.com/valkey-io/valkey-search/pull/1263 It's needs reviewers, Yair said he might be able to. 
Seems like a major difference is the Snowball version that's being used, we're on 3 and Redis uses 2. Mark asked if it could just be swapped -- unknown.

A PR to include benchmarking landed recently. It can be used on open PR's to do performance testing. Some more Github setup is pending to include perf testing of the base performance vs the performance of a PR, based on a custom labeling. Just need to add or re-add a label to a PR to invoke it. There is also a longer version that runs daily. Karthik will update the user guide section of the wiki to include the documentation for this. Yair commented that having the deployment workflow steps work with the devcontainer to make it easier to deploy. There is also a dashboard (WIP). 

Yair has a PR for code coverage -- not submitted yet (needs approval). It uses the same flow as Valkey core. reports both unit and integration test individually as well as combined. doesn't block submission. It's part of pre-submit workflow. Discussion about blocking criteria is delayed until we get some more experience.
