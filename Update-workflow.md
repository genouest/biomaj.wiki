A bank is updated only under certain conditions and configuration

1. Get release from remote server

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

2. If no_release

```
    get release from last updated file dae
```

2. if release could be extracted:

```
    if last session was successful (no update needed or full updated completed)
      if release in existing production directories
         do not update
      else update
    else
      if failure occured in download
        update
```