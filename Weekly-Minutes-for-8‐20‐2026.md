reviewed previous minutes. Some decisions need to be main w.r.t. dev metrics, etc. Also the CI automation was reviewed.

Changing the meeting time. 9:30am was suggested. 

Talked to improving about getting their work in. They will focus on vector_range, which is a gate keeper to some desirable integrations.

Intel (Eshe), updated the SVS RFC and addressed first round feedback. POC code will be updated and moved to the submodule architecture.

Features: scoring, hybrid, shared memory, vector_range, filter. Nice to have: float16, alias. Bug fixes. Perf optimizations.

Allen talked about shared memory PR review process. Since there had been one previous code review, this round was being done from as a three-stage testing-driven review. The first stage focussed on the main-thread vector registry and has generated multiple problems. The second stage will focus on the ingestion engine. Third stage will be save/restore. Allen agreed to deliver the results of the first stage to Yair.

Yair talked about time sliced mutex usage. There is some usage on the main thread in the current code. There was a discussion about FT._DEBUG command being unsafe for production environment. As long as there's a clear mechanism to suppress the availability of non-production worth commands in FT._DEBUG we're good with them being there. 





