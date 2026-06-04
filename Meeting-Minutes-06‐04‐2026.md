Discussion about clang vs gcc. Clang has static lock checking, but is claim to be slightly less performant. A desire to get the extra checking from clang into the CI flow was expressed. Mark volunteered to dig into the issue. Allen has a PR https://github.com/valkey-io/valkey-search/pull/1082 that fixes some of the locking issues.

Mark would like to discuss Abseil incorporation/usage. This was suggested to be done offline not in this meeting.

Yair raised issues with handling of multi/exec. The current code assumes it's rare and that hasn't proved out to be true. Fixing this requires changes in the engine. Hopefully this gets done in the 10.x timeframe. Allen has some thoughts on this: https://github.com/valkey-io/valkey/issues/2415

Allen wrote up a proposed governance doc and request comments: https://github.com/valkey-io/valkey-search/pull/1102
