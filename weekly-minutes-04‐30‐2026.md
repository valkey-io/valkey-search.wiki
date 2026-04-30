Allen has a PR for FLOAT16/BFLOAT16. It enables native simsimd on all arm & xa86 but is disabled on macos build. Should be available for better review soon. He used claude and it only took about 2 days of work.

Allen also has a pr for FILTER. This work flushed out several bugs in FT.AGGREGATE. PRs are up for this.

We're starting to accumulate a lot of PR's that need review/merging.

Yair suggested we unleash claude on a generalized bug hunt. Allen wondered if there isn't already github tooling for this.

Karthik shows a performance issue with Tags and a fix, which needs review.

Yair talked about performance issue with vector vs. Redisearch. Khawaja (Momento) did some benchmarking. Discovered that the SIMD optimizations weren't enabled by default. Fixing this reduced the delta from 2x to about 15%. Moving to larger vector sizes narrows the gap. Our single query latency was very bad, but throughput was better. But still down about 15%. Yair plans to dig into this after Unlocked next week and his work on shared memory. Allen wonders whether the chunking or lack of huge pages isn't the root issue here.

Talked about improving the test time by using different base classes in the integration tests so that we don't restart the server on every test. Sounds like a job for AI. Improving the github framework so that an LLM looks for cases of this would be helpful.


