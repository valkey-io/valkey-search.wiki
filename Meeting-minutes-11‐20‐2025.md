save/restore is approved.

shared memory comments are updated after second review. Back to Jim for review of review.

back on versioning & DBnum !=0.

Talked about metadata changes. Agreed on switching to a model that has a single source of truth for replicas. Current model is that whole metadata trees are sent across the wire and each node does it's own reconciliation. This results in scenarios where the replicas are temporarily out-of-sync with the primary and thus may be in a state where the replication stream can't be honored -- which is a problem. 

The proposal is to eliminate replicas from participating in any metadata mutation -- only the primaries. An internal-only command will get created which takes a new metadata tree as a protobuf blob. When executed, this command then performs the local reconciliation logic, i.e., each individual object in the tree goes the reconciliation logic (create, drop, drop/re-create, ...). This command will get executed on both primaries and secondaries. This command is the only way to actually mutate metadata.

The existing grpc receiver for the "new metadata tree" now is reduced to simply forwarding this new tree to the new internal command. The only logic that  the grpc receiver is permitted to do is to drop the newly received tree if it determines that it's totally redundant. No other decision by the grpc can be performed as it will be out-of-date when the command gets executed.

User initiated metadata commands, FT.CREATE, FT.DROP... don't require any modification, no additional decoration of version numbers, etc. is required.



