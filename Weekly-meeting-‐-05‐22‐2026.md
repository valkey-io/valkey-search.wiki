Alex presented the proposed array extension to the expression evaluation engine: https://github.com/valkey-io/valkey-doc/pull/444 It was suggested that perhaps instead of calling these Arrays, we call them lists. This matches the "ToList" function which drives the need for this data type. A decision on this type of extension was postponed to the next meeting to allow some think time.

A lot of discussion about compatibility issues. The scheme documented in PR https://github.com/valkey-io/valkey-search/pull/981 was discussed and approved with the caveat of reducing the promised duration of legacy fixes (to at least one major release, not two as documented). Allen will update this PR and get it on the agenda for the next Core meeting. Yair suggested that the system record usage of "legacy" features such that customers could inquire about their usage.

Issues with CPU compatibility were discussed, it was agreed that by default we should be building our SIMD code for the recent versions of the vector instructions sets (recent as in available in CPUs at least a few years). Ideally the code should automatically downgrade itself -- but it was not clear if SIMSIMD actually did this.

Another issue was the specific version of Redisearch that would be used to drive the compatibility testing. This was resolved to be the latest production release from Redis on hub.docker.com, which appears to be "redis:latest".

Kartik mentioned that a performance dashboard would be coming soon. After some discussion, running in periodically (once a day?) was considered adequate.

