Updated release status. RC2 is planned for tomorrow. May do an RC3 next week if it's substantially better. Still holding to 3/10 GA date.

Endurance test failure #643 is getting closer to resolution we have a small test case that' related to hash expiration with a short ttl.

Recent testing of ingestion rates is showing some very slow numbers. Just starting to investigate.

Docs need to be updated to include "available since" tables. Roberto says he will do this. Also we want to have a banner that shows the latest status of the 1.2 release (so people aren't confused that it's already available).

The contention problem was discussed and Yair can up with a good solution. We agreed that the livelock problem with the current code isn't a GA blocker, provided we get it fixed in an early patch version.

