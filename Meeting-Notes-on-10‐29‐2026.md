Reviewed the status of the upcoming GA release. Originally planned for 11/2, we won't make that date. The core is now planning mid-November and we were optimistic that we could be ready by then.

The PR from Intel for vector quantization was discussed. Yair had reviewed and approved it. Allen wants to make another pass over it and promised to try to get that done over the weekend. The question of whether it would get included in 1.3 was raised and Allen wanted to delay a decision on that until he'd reviewed the code, so we'll pick that back up next week.

The VectorRange algorithm redo was discussed, Allen reviewed it and there are a few small things to get fixed and then it'll be ready to go.

While on vacation, Allen discovered that coordinated rehashing of some of the internal maps can cause long mainthread pauses (multiple seconds). He has a PR to fix that, but Yair suggested an alternative implementation which he's exploring. This is a GA blocker. But the fix is relatively straightforward and should be low risk.