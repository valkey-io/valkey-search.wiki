# Agenda
* Review of in-progress activities
   - Blog
   - 1.0.1 Release Update
   - Shared Memory
   - Aggregation
   - Consistency
* Review RFC and Use-Cases for TEXT search [RFC](https://github.com/valkey-io/valkey-search/pull/12)
* Review TEXT search design [Design](https://github.com/valkey-io/valkey-search/pull/46)
   - Query Parser Rework Proposal (Karthik)
   - Ingestion Pipeline
      + Languages
   - Index Structures
   - Query Operators
      + Word Match
      + Phrase Match
      + Fuzzy Match
      + Timeout
   - Development Methodology
     + Code Merging Strategy
     + Test Development Strategy



## Introductions

## Blog
Author's say Blog is done, needs to be converted to markdown and made into a PR. Yair will convert to markdown and submit a PR today. Yair suggests a blog post monthly. Need a topic list will make an issue out of it -- Yair will do it.

## 1.0.1 Release
Release cut, but didn't build on docker containers. Just merged all of main into 1.0. Qu created the release notes. Waiting for confirmation on build is OK. Appears to be a gap in automation, need to update valkey-extensions on each release and that's where the failure was. Merged a fix last nite, should be OK in the valkey-search repo.

Should be able to cut the official 1.0.1 later today (Qu).

## Shared Memory
Believe that engine change will be published end of next week. This is has been discussed with TSC and Yair believes the design is oked. Targeting the 9.0 Valkey Release. Using a ref-counting approach. Need to modify valkey-search to properly do cosine with un-normalized vectors (as discussed between yair and allen). Yair will write a short description as a design doc and PR that. 

## Projects Administration
Projects get created under the valkey-search sub-repo and aren't publicly visible. Madelyn is reconfiguring the visibility control. 

## Aggregation
ALllen update the status. Future parallelism. Extension of functions / data types. Use-cases for future expansion.

## Consistency
For backfill issue, we agree to have the decoration. The default will be configurable. Agreed that a separate error for non-partial when a backfill is still in progress.

Jacob believes that full save/restore is required to make this consistency stuff work (including mutation queue and all indexes). There's a backfill on rdbload.

w.r.t. global consistency, Jim believes we should move to doing the broadcast on the FT.CREATE operations and maybe on FT.INFO also.
Jacob proposes a more generic Valkey core operation for long-running operations. That kicked off a lot of discussion and he'll write up a proposal.

Allen will writeup a more coherent set of consistency fixes/improvements.

Adding decoration for search consistency is agreed. Details are TBD.

## Full Text
significant discussions about potential time/space optimizations.
Need to update for 100K indexes.

The RFC needs updating with example search operations.

Concern about the space consumption was expressed. 

## Branching
feature branch in valkey-search. Merging to the feature-branch is controlled through an access list.

## Releases
Semantic versioning is good. Module should check against the core. Search releases don't need to support older Valkey versions -- optional.

## Query Parser
Agreed to stay with recursive descent and not provide generic support for Query Modifying Attributes (QMA). Karthik will estimate time.

## Roadmap 1.1 (after valkey 9 GA)
1. Shared Memory
2. Aggregation
3. Consistency improvements
4. Eliminate Vector requirement in search (Query processor)









