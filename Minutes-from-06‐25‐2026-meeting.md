1.2.1 status update.

40-ish backported fixes

Intel Presented for most of the session

An RFC was shown from another repo. Eshe agreed to make a PR for this against the valkey-search repo.

There was discussion about deployment models for both the open source and proprietary version of the code. It was suggested that the proprietary version could be made into a loadable Valkey module and the cross-module API could be used to integrate the algorithms from the loadable code into the search engine.

Eshe showed that the open source SVS algorithm was about 15% faster than HNSW. The performance of the open source quantization algorithm was requested as without significant differentiation between the existing HNSW algorithm it wouldn't make sense for the project to incorporate another algo.

