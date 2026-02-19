RC1 docs are live now!

Roberto is working on a getting started guide.

Need to have a versioning policy.

Need to have a backport policy. 

Need to have an issue to track backporting. Create a project for 1.1 and 1.0 to track backports. 

Allen agreed to scan past bugs and assign them to a project. Yair volunteered to do the backporting.

Agreed to use to labels to track stuff.

RC1 testing.

Some query perf testing has been done.

Ingestion perf hasn't started, known to have some locking problems.

testing with simultaneous read/write hasn't started in earnest yet.

some Endurance has been done.

The ASAN workflow wasn't failing on memory leaks, so we have a bunch of leaks in the current code. This may be disturbing the perf #'s

Working on merging the performance results tool into OSS, PR is up but waiting for a reviewer.




