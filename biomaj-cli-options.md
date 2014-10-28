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

--publish / publish: Publish bank as current release to use
    [MANDATORY]
    --bank=xx / bank: name of the bank to update
    --release=xx / release: release of the bank to publish
```