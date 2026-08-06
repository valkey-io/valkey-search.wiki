* Yair - Has PR for Shared Memory with updates on it. In process of being reviewed. Needs bandwidth from a new reviewer OR will be reviewed when Allen is back next week.

* Yair - Introducing a change that will bring a clang-tidy. Today, we only use clang-format. Based on config, it surfaces issues and violations. As part of enablement of the PR, it will be run through out the code base. From this point on, there will be an additional violation. Helps with unused includes, syntax IF statements, places where you might be returning by value when it should be return by ref, etc.

* Karthik - Will raise an issue on Config & Metrics & FT.DEBUG Visibility - Right now, we are inconsistent in terms of how they are controlled - debug-mode, info-developer-visibility, and access based on admin clients respectively. Also, debug-mode being immutable makes this unusable in any managed setting. Will post an issue in valkey-search with options for how we can unify and make this useful for those managing servers.

* Karthik - There is also a bug in HNSW & allow replace delete logic wrt label duplication. I shared this with Yair in case he has time to look if there is any follow up required. https://github.com/valkey-io/valkey-search/pull/1283/

* Eshe - Planning to raise a PR following up on "Proposal for SVS_VAMANA compression algorithms to valkey-search" 