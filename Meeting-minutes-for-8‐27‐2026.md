Project board updated with release plans.

RFC for multi-language support. It has differences between Redisearch and what's being implemented now: https://github.com/valkey-io/valkey-search/pull/1279. The PR is https://github.com/valkey-io/valkey-search/pull/1263 It's needs reviewers, Yair said he might be able to. 
Seems like a major difference is the Snowball version that's being used, we're on 3 and Redis uses 2. Mark asked if it could just be swapped -- unknown.

A PR to include benchmarking landed recently. It can be used on open PR's to do performance testing. Some more Github setup is pending to include perf testing of the base performance vs the performance of a PR, based on a custom labeling. Just need to add or re-add a label to a PR to invoke it. There is also a longer version that runs daily. Karthik will update the user guide section of the wiki to include the documentation for this. Yair commented that having the deployment workflow steps work with the devcontainer to make it easier to deploy. There is also a dashboard (WIP). 

Yair has a PR for code coverage -- not submitted yet (needs approval). It uses the same flow as Valkey core. reports both unit and integration test individually as well as combined. doesn't block submission. It's part of pre-submit workflow. Discussion about blocking criteria is delayed until we get some more experience. Allen asked to get pinged when it's ready to be reviewed so we can fast-track it's merging.

Memory sharing PR's have been merged (a latent bug has another PR). Workflow changes in the PR accelerated the regression runs.

Yair want's to enforce clang-tidy on future commits (tighter than just the clang-format we use today). Before landing it want to get clean. This will get delayed until after 1.3 release.

Aksha has a PR (https://github.com/valkey-io/valkey-search/pull/1323) that describes a proposed mechanism to automatically assign reviewers to PRs. Allen asked about creating a dashboard to see how PRs are assigned on a per-person basis.

Ahksha has a PR to the core for defrag, hope to get it into 9.2 core. Once this lands, Allen says that a "poor man's" defrag on the module side would be easy to do (just re-ingest keys). Ahksa did some work to see that just re-ingesting does improve the defrag ratio. This needs the "same data -> no change" optimization in the vector index. Yair promised to re-implement that optimization.

The filtering on SVS proposal was discussed, including timeout. The filtering implementation of the existing library is different, but the need to match the required Valkey semantics was discussed -- especially the early-return/partial results needs to be added. Eshe thinks it won't be a large lift.


