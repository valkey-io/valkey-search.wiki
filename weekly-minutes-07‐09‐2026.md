1.2.1 release happened. Lots of bugs fixes, some perf improvements. Next up is 1.1 and 1.0 backports, but just a limited number of patches.

Release page on wiki shows 1.1 as obsolete, but doesn't have official end of support. Proposed to have 1 year end-of-support date.

shared memory PRs are up, lots of churn on those in the last week or so (thanks to Gemini). Should be stable now. 

Yair volunteered to review Allen's filter patch.

Yair looking at introducing a custom allocator to each datatype and looking at performance. For rax, the data shows close to a 2x insertion speed improvement. We don't know how much speedup of the ingestion pipeline itself will result from this. Yair said he would measure the overall ingestion.

Eshe says she's in the process of implementing more stuff. Wants time on the agenda next week for the proprietary stuff. Would put up a PR later this week.

Alex will restart on the aggregation functions. Working on vector_range hopefully done in next day or two. Also on ALIAS stuff, mostly fixed up locally. There are some inconsistencies with Redisearch w.r.t. collisions on index and alias names. A suggested resolution was made -- allow alias to hide a physical index and be consistent in ft.aliasadd and ft.aliasupdate. Will get updates on slack.

Mark needs to connect with Nivesh w.r.t. changes in the build system. 



