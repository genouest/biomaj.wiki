Command line option / option name: description

```
--config / config: global.properties file path

--status / status: list of banks with published release
    [OPTIONAL]
    --bank=xx / bank: Get status details of bank

--update / update: Update bank
    [MANDATORY]
    --bank=xx / bank: name of the bank to update
    [OPTIONAL]
    --publish / publish: after update set as *current* version
    --fromscratch / fromscratch: force a new update cycle, even if release is identical, release will be incremented like (myrel_1)

--publish / publish: Publish bank as current release to use
    [MANDATORY]
    --bank=xx / bank: name of the bank to update
    --release=xx / release: release of the bank to publish

--remove / remove: Remove bank release (files and database)
    [MANDATORY]
    --bank=xx / bank: name of the bank to update
    --release=xx / release: release of the bank to remove

    Release must not be the *current* version. If this is the case, publish a new release before.
```