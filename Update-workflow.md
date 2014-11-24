A bank is updated only under certain conditions and configuration

if fromscratch option is set, bank is fully updated in any case

Get release from remote server

```
    If release.file not empty:
      Get remote file matching regular expression
      if release.regexp not empty:
        Extract release from file with regexp
      if release.file contains match expression like myfile_(\d+).txt:
        Extract release from file name
      else no_release
    else no_release
```

If no_release

```
    get release from last updated file dae
```

if release could be extracted:

```
    if last session was successful (no update needed or full updated completed)
      if release in existing production directories
         do not update
      else update
    else
      if failure occured in download
        update
```

Once release is determined, files are downloaded in offline directory and optionally uncompressed.
Then local files regular expression is matched against files in offline directory.
All files matching regular expression are copied to the release directroy in a subdirectroy named **flat**