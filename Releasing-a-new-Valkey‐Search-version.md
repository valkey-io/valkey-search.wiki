## Procedure for a new release

Create a tracking issue for the release (title it after the version, e.g. Release 1.3.0) and copy the relevant checklist below into it, so progress is visible and each step can be checked off. Then work through the steps. Example : https://github.com/valkey-io/valkey-search/issues/1216. 

## Patch Release Checklist

#### Prerequisite
- [ ] 1. Make a list of all the commits (especially the ones with label `bug`) there were added to the main branch after last patch release for this branch (e.g. https://github.com/valkey-io/valkey-search/compare/1.2...main) and audit which changes need to be backported for this patch release. Run this by a valkey-search maintainer.
- [ ] 2. Make a list of all the open issues and open PRs that need to be closed and added to this patch (especially the ones with label `bug`, and which are part of the project board , e.g https://github.com/orgs/valkey-io/projects/58/views/1) and communicate a code cutoff date in the OSS weekly meeting.
- [ ] 3. Whichever change needs to be backported, ask a maintainer to add those items to respective release branch's project board and mark the status "To be backported" so that valkey-ci-agent can generate auto backport PRs. To understand how to the backporting agent works see `BACKPORTING.md` https://github.com/valkey-io/valkey-search/blob/main/BACKPORTING.md. You will need to keep an eye on backport PRs opened by the agent and review them and ask a mainatiner to merge them e.g https://github.com/valkey-io/valkey-search/pull/1212. (For merging backport PRs you can ask the maintainer to `Set DCO to pass` to fix failing DCO check as agent does not signoff) ( Also please don't squash and merge backport PRs) 
- [ ] 4. Once all changes backported. Verify we didn't introduce a breaking change in the patch release. e.g . new functionality, new info/configs, changes that affect memory profile , RDB changes . etc...

#### Release Checklist (MAINTAINER ONLY)
- [ ] 1. Confirm all fixes for this patch are merged and backported onto the release branch (check the project board).
- [ ] 2. Move released PRs from "To be backported" to "Done" on the project board.
- [ ] 3. Submit a PR to the release branch updating `src/version.h` and the release notes / `00-RELEASENOTES`: (This can be done by a non maintainer)
   - [ ] set `kModuleVersion` to the new version (e.g. 1.2.0 -> 1.2.1)
   - [ ] set `MODULE_RELEASE_STAGE` to `ga`
   - [ ] if this patch adds a new metadata encoding (rare), add the corresponding `kReleaseXY` constant
   - [ ] confirm `kMinimumServerVersion` is still correct
   - [ ] (1.0 branch only) version is inline in `src/module_loader.cc` (`MODULE_VERSION`), not `version.h`
   - [ ] Add patch release notes to `00-RELEASENOTES`
- [ ] 4. Confirm CI is green on the release branch (unit, ASAN/TSAN, integration, macOS, clang-tidy/format, spell check).
- [ ] 5. Cut the release at [github.com/valkey-io/valkey-search/releases/new](https://github.com/valkey-io/valkey-search/releases)  , based on the release branch (e.g. `1.2`), tagged with the version (e.g. `1.2.1`). Name the release after the version.
- [ ] 6. Verify `trigger-search-release.yml` fired and dispatched `search-release` to `valkey-bundle`.
- [ ] 7. Review and merge the resulting `valkey-bundle` PR (packaged extension update).
- [ ] 8. Verify the release artifacts / downloads are available.

## Major/Minor Release Checklist

#### Prerequisite
- [ ] 1. Make sure all feature work to be added to the Major/minor release is done and audit all changes included for this release. Run this by a valkey-search maintainer.
- [ ] 2. Make a list of all the open issues and open PRs that need to be closed and added before the release (part of the project board , e.g https://github.com/orgs/valkey-io/projects/58/views/1) and communicate a code cutoff date in the OSS weekly meeting.

#### Release Checklist (MAINTAINER ONLY)
- [ ] 1. Confirm all fixes for this patch are merged and backported onto the release branch (check the project board).
- [ ] 2. Create the release branch, named major.minor (e.g. `1.3`), forked from `main` at feature freeze and create a Github project board for the release branch
- [ ] 3. Register the new branch for automated backporting for future: add a "To be backported" status option, and PR the branch + project number into valkey-ci-agents repos.yml e.g https://github.com/valkey-io/valkey-ci-agent/pull/10 
- [ ] 4. Submit a PR to the release branch updating `src/version.h` and the release notes / `00-RELEASENOTES`: (This can be done by a non maintainer)
   - [ ] set `kModuleVersion` to the new version (e.g. 1.2.0 -> 1.3.0)
   - [ ] set `MODULE_RELEASE_STAGE`  to `rc1` (then `rc2`, ... for later RCs; `ga` for the final release)
   - [ ] if this patch adds a new metadata encoding (rare), add the corresponding `kReleaseXY` constant
   - [ ] confirm `kMinimumServerVersion` is still correct
   - [ ] Add release notes to `00-RELEASENOTES`
   - [ ] tag maintainers / TSC members for review
- [ ] 5. Confirm CI is green on the release branch (unit, ASAN/TSAN, integration, macOS, clang-tidy/format, spell check).
- [ ] 6. Cut the release at [github.com/valkey-io/valkey-search/releases/new](https://github.com/valkey-io/valkey-search/releases)  , based on the release branch, tagged with the version (e.g. `1.3.0-rc1`, later `1.3.0`). Name the release after the version
- [ ] 7. Verify `trigger-search-release.yml` fired and dispatched `search-release` to `valkey-bundle`.
- [ ] 8. Review and merge the resulting `valkey-bundle` PR (packaged extension update).
- [ ] 9. Verify the release artifacts / downloads are available.
- [ ] 10. For each further RC, repeat steps 4-9 advancing `MODULE_RELEASE_STAGE` (`rc2`, ...); for the final release set it to `ga`.
- [ ] 11. After GA, open the next development cycle on `main` (set `MODULE_RELEASE_STAGE` back to `dev`).



### How releases are structured

* main is the development branch — never released directly (00-RELEASENOTES is a placeholder there). On main, MODULE_RELEASE_STAGE is "dev".
* At a partial feature freeze, main is forked into a stable release branch (e.g. 1.0, 1.1, 1.2).
* Patch releases are cut from the corresponding stable branch after bug fixes are backported onto it.
* Publishing a GitHub Release fires trigger-search-release.yml, which dispatches a search-release event to valkey-bundle to update the packaged extension.

### The release-stage lifecycle (MODULE_RELEASE_STAGE in version.h)

dev (on main) → rc1, rc2, … rcN (during release-candidate staging on the release branch) → ga (when the version is released).

-----

Reference : https://github.com/valkey-io/valkey/wiki/Releasing-a-new-Valkey-version
