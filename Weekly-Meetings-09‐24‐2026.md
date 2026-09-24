Work is ongoing on Vector range a recent review turned up issues. Expect these to be resolved in next 2-3 days.

We reviewed the P1 PRs it looks like at least another week will be required (exclusive of vector-range) before an RC1 is possible.

Reviewed the performance measurement system. The dashboard isn't available to us yet, hopefully this will get resolved soon (Roshan). You can get a per-PR review by labelling it appropriately. Mohan agreed to look into better formatting of the output from the test runs which seems very dense and hard to read. Shaopeng is working on adding FT.HYBRID tests. It was pointed out that the cluster testing was synthetic and useful for development purposes by not useful as a true metric of multi-node cluster performance.

Intel needs a reviewer assigned. Yair or Allen -- need to decide. Expect first PRs in the next week or so. Will start with a separate branch, but can merge into main once the major architectural issues are resolved. The save/restore question for SVS was discussed, and postponed until we get a better handle on what the actual ingestion performance profile is. This doesn't seem to be a risk, the SVS library has save/restore primitives, so it should be easy to implement save/restore.

Allen will be on a plane next time. Yair will drive.