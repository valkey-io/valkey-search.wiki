Intel would like to present their SVS search implementation on 6/25. This is likely to take the entire timeslot. They propose to review the architecture and performance numbers. There was discussion about how to support their desire for a proprietary extension. It was discussed that having a defined extension mechanism (similar to Valkey Modules), just for the search module itself is a potential solution.

Some discussion about the build system, the current arrangement of multiple static libraries with complex inter-relationship and dependencies is something that seems to serve no value and should get eliminated in favor of something simpler. Mark is going to dig in.

The maintenance & governance doc got one reviewer (Thanks Jacob!). 

We found 3 channels in Slack for Valkey, the valkey-search-module channel will get closed.

The 1.2 project was updated with issues/prs that need to get resolved to create a 1.2.1. Please get your fixes in soon!