AWS proposed a 1.3 with major contents and a proposed schedule. See [here](https://docs.google.com/document/d/1_KOY86myqBw3i38RRGSwRb4f7uO8AIos/edit?usp=sharing&ouid=108011237591807090730&rtpof=true&sd=true)

Suggesting about a 3-month release cadence seems good. Especially for a codebase that's undergoing a high-rate of change.

Want to revisit the bundle releases, is there a way to get bundles available with module releases that are out-of-sync with the major Valkey Release. We discussed talking to the bundles team to figure out a way to do this. Worst case is that the search repo could have it's own bundle, but getting it done in the main bundle repo is preferred.

The actual availability of FT.HYBRID in this release is still tbd, it can be developed in parallel with scoring, but can't be completed until that's available.

A problem with ostringstream usage and the memory allocation redirection code was found. The root cause isn't fully understood.

