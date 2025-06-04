# agenda

* Valkey-search 1.0 build issues for valkey-extensions
* How to add items to 1.1.0 project
* Valkey-search 1.0.1 release scope and date.

# Minutes

* The recommended approach for building valkey-extensions is to use the developer Docker environment.
* Yair will create the 1.1.0 project under the valkey-search repository.
* Yana has addressed all comments on the current PR.
* The valkey-search 1.0.1 release is targeted for early next week. The planned scope includes:
  * Fix for the TLS port bug
  * Memory leak resolution
  * Compilation issue fix
* Enhancement to stop ingestion under memory pressure
* Yair to draft a document outlining awareness-raising channels.
* Christoph to share a document on operational best practices.
* We should find an owner for benchmarking the latest Redis vector search
