# Global properties

The main configuration, shared by all banks, is in the *global.properties* file. It can also be superseeded by a file in user home directory *~/.biomaj.cfg* (optional).

From API, file can be specified with BiomajConfig.load_config(path_to_config)

The mandatory parameters are:

```
[GENERAL]
conf.dir=/etc/biomaj/db_properties
log.dir=/var/log/biomaj

db.url=mongodb://localhost:27017
db.name=biomaj
```

# Bank configuration

Each bank owns its configuration file. It must be named **bank_name**.properties and located in *conf.dir*.
The bank configuration file can override any global configuration expect above mandatory parameters.