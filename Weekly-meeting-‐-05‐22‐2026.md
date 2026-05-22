Alex presented the proposed array extension to the expression evaluation engine: https://github.com/valkey-io/valkey-doc/pull/444 It was suggested that perhaps instead of calling these Arrays, we call them lists. This matches the "ToList" function which drives the need for this data type. A decision on this type of extension was postponed to the next meeting to allow some think time.

A lot of discussion about compatibility issues. The scheme documented in PR https://github.com/valkey-io/valkey-search/pull/981 was discussed and approved with the caveat of reducing the promised duration of legacy fixes (to at least one major release, not two as documented). Allen will update this PR and get it on the agenda for the next Core meeting. Yair suggested that the system record usage of "legacy" features such that customers could inquire about their usage.

Issues with CPU compatibility were discussed, it was agreed that by default we should be building our SIMD code for the recent versions of the vector instructions sets (recent as in available in CPUs at least a few years). Ideally the code should automatically downgrade itself -- but it was not clear if SIMSIMD actually did this.

Another issue was the specific version of Redisearch that would be used to drive the compatibility testing. This was resolved to be the latest production release from Redis on hub.docker.com, which appears to be "redis:latest".

Kartik mentioned that a performance dashboard would be coming soon. After some discussion, running in periodically (once a day?) was considered adequate.

Yair stated he was very close to completing the PR for shared memory.

There was discussion about future Roadmap. The current plan of a 2.0 to coincide with the core 10.x release was discussed. This release would rely on 10.x core enhancements to improve the performance of result generation (a huge bottleneck right now). The possibility of a 1.3 interim release that would be based on 9.x core was also discussed as a possibility. Also discussed was formalizing the idea that only even numbered minor releases would be LTS. Thus 1.1 would have already been eclipsed by 1.2 and the future 1.3 would be eclipsed by 2.0. Allen agreed to write this down.

