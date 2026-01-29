* Karthik described many of the optimizations that he has done for the text processing. Mostly associated with figuring out when to avoid the prefilter evaluator.
* Yair's new sharded atomic class looks like it should replace virtually all existing atomic statistics counters.
* We're almost 2 weeks from code cutoff for the next release which is targeted for 2/25.
* Jacob back ported a number of bugs into the 1.1 code branch. A patch release looks desirable.
* Jacob pointed out that we changed the FT.INFO format from 1.0 to 1.1, which looks like a breaking change that perhaps shouldn't have been done. After much discussion it was decided that we should revert to the 1.0 structural format for 1.2 AND to put out a patch to make the 1.1 have the new format. Basically this will mean that 1.1 will have breaking change in a patch release. We don't like that, but given the expected number of users of 1.1 being small this was decided as the best path forward.

