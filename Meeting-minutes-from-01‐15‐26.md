Discussed Elia's PR to change the architecture for cross-node replication of metadata information. This PR forces cross-shard metadata mutations to only be performed by primaries with replicas getting the mutation via the replication channel. This means that each primary locally converts a cross-shard metadata mutation to be reflected back as an internal command that's processed down the replication channel.

Will name the FT release 1.2 since there's no breaking change. This is required to get into the 9.1 bundle.

Single-slot indexes have a PR. this will land later this week.

Allen has tested index capability until to the 1000's with no significant degradation. Plans to raise the limit to 1K or 10K.

Hope to get "noinitialscan" into the code, the 2.0 RDB format is required to make this work correctly.

Substantial performance optimization has been performed, details are TDB. 

Landed a PR that tracks mutations that happen while queries are in-flight, this allows the post-validation to be skipped if none of the keys were actually mutated during the query.


