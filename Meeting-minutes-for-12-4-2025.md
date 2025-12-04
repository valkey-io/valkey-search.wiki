* Allen will generate agenda for 1/6-1/8 meeting. 
** Block diagram
** detail of ingestion
** detail of query
** benchmarks
** Include scope, what's implemented and what's. The RFC is being kept up to date.
** What might be in next release.

* Outline in the wiki for documentation

* File bug on cluster map update(CLUSTER SLOTS), Jacob says it can be fixed in 9.0.1, Karthik will open an issue in the core.

* Discussion about supporting older server versions. Bottom line is if it's not tested then we can't support it. Discussion about rejecting older version or generating a warning.

* Compatibility with 3rd party stuff like Langchain was raised. AWS says they are working on identifying and having a plan to solve some of these. Combination of adding some FT keywords like SCORE & WEIGHT and only accepting them when they would no effect (i.e., when the new value is 1.0).






