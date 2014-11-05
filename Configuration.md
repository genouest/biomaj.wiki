# Global properties

The main configuration, shared by all banks, is in the *global.properties* file. It can also be superseeded by a file in user home directory *~/.biomaj.cfg* (optional).

From API, file can be specified with BiomajConfig.load_config(path_to_config)

## Mandatory parameters

```
[GENERAL]
conf.dir=/etc/biomaj/db_properties
log.dir=/var/log/biomaj
process.dir=/usr/share/biomaj/conf/process
#The root directory where all databases are stored.
#If your data is not stored under one directory hirearchy
#you can override this value in the database properties file.
data.dir=/var/lib/biomaj

db.url=mongodb://localhost:27017
db.name=biomaj

```

## Optional parameters

```

#The historic log file is generated in log/
#define level information for output : DEBUG,INFO,WARN,ERR
historic.logfile.level=DEBUG

#----------------
# Mail Configuration
#---------------

#Uncomment thes lines if you want receive mail when the workflow is finished
mail.smtp.host=
mail.admin=
mail.from=

#Number of thread during the processes management
bank.num.threads=4

#Number of threads to use for downloading
files.num.threads=4

#to keep more than one release increase this value
keep.old.version=0

http.parse.dir.line=<img[\s]+src="[\S]+"[\s]+alt="\[DIR\]"[\s]*/?>[\s]*<a[\s]+href="([\S]+)/"[\s]*>.*([\d]{2}-[\w\d]{2,5}-[\d]{4}\s[\d]{2}:[\d]{2})
http.parse.file.line=<img[\s]+src="[\S]+"[\s]+alt="\[[\s]+\]"[\s]*/?>[\s]<a[\s]+href="([\S]+)".*([\d]{2}-[\w\d]{2,5}-[\d]{4}\s[\d]{2}:[\d]{2})[\s]+([\d\.]+[MKG]{0,1})

http.group.dir.name=1
http.group.dir.date=2
http.group.file.name=1
http.group.file.date=2
http.group.file.size=3

# Bank default access
visibility.default=public


```

## Not yet implemented options

```
#---------------------
#Proxy authentification
#---------------------
#proxyHost=
#proxyPort=
#proxyUser=
#proxyPassword=

```

## Deprecated options

```
#Link copy property
do.link.copy=true


#Needed if data sources are contains in an archive
log.files=true
local.files.excluded=\\.panfs.*

#---------------------
# PROTOCOL
#-------------------
#possible values : ftp, http, rsync, local
port=21
username=anonymous
password=anonymous@nowhere.com

#access user for production directories
production.directory.chmod=775


```
# Bank configuration

Each bank owns its configuration file. It must be named **bank_name**.properties and located in *conf.dir*.
The bank configuration file can override any global configuration expect above mandatory parameters.

```
# Bank dependencies : depends=bankA,bankB
# dependent bank may themselves depend on other banks
depends=

# ftp, http, local
protocol=ftp
# for non local
# server=
server=ftp.ncbi.nih.gov
remote.dir=/blast/db/FASTA/

release.file=
release.regexp=
release.file.compressed=

# No leading slash
remote.files=^alu.*\.gz$

# No leading slash
local.files=^alu\.(a|n).*


#Uncomment if you don't want to extract the data files.
#no.extract=true
```
