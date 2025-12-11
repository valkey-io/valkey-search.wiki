Work has started on fleshing out the wiki for search. A theory of operation chapter was upload and a developer notes section was created.

A proposal to eliminate redundant post-filtering was upload and discussed.

The incompatibility of the ingestion of invalid fields was discussed. Allen will provide repro capabilities to Jacob who will try to get it fixed. We concluded that a pre-validation step would be the best solution. This lead to a discussion that this machinery might be the start of a way to get to true point-in-time consistency for CMD searches.

Karthik discussed the need to move the LIMIT clause to being applied during the background search phase.