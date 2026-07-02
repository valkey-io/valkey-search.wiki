## Procedure for a new release

Create a tracking issue for the release (title it after the version, e.g. Release 1.3.0), you can see issue templates for patch and major/minor version checklists when you try to create a new issue. This checklist so that release progress is visible and each step can be checked off. Then work through the steps. Example: https://github.com/valkey-io/valkey-search/issues/1216. 

## Patch Release Checklist

https://github.com/valkey-io/valkey-search/blob/main/.github/ISSUE_TEMPLATE/patch-release-checklist.md

## Major/Minor Release Checklist

https://github.com/valkey-io/valkey-search/blob/main/.github/ISSUE_TEMPLATE/major-minor-release-checklist.md

### How releases are structured

* main is the development branch — never released directly (00-RELEASENOTES is a placeholder there). On main, MODULE_RELEASE_STAGE is "dev".
* At a partial feature freeze, main is forked into a stable release branch (e.g. 1.0, 1.1, 1.2).
* Patch releases are cut from the corresponding stable branch after bug fixes are backported onto it.
* Publishing a GitHub Release fires trigger-search-release.yml, which dispatches a search-release event to valkey-bundle to update the packaged extension.

### The release-stage lifecycle (MODULE_RELEASE_STAGE in version.h)

dev (on main) → rc1, rc2, … rcN (during release-candidate staging on the release branch) → ga (when the version is released).

-----

Reference : https://github.com/valkey-io/valkey/wiki/Releasing-a-new-Valkey-version
