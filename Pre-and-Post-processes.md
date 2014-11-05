# Processes

## Postprocesses

Post processes are defined in conf via BLOCKS property.

BLOCKS defines some META processes. Each block is executed sequentially
META processes are executed in parallel.

Each META define a list of process to execute sequentially.

By default, 2 threads are defined for parallel execution.

    BLOCKS=BLOCK1,BLOCK2
    BLOCK1.db.post.process=META0
    BLOCK2.db.post.process=META1,META2,META3
    META0=PROC0
    META1=PROC1,PROC2
    META2=PROC3
    META3=PROC4,PROC5

    PROC0.name=test0
    PROC0.desc=sample test
    PROC0.cluster=false
    PROC0.type=test
    # Command to execute, in process.dir or path
    PROC0.exe=echo
    # Arguments
    PROC0.args=test $datadir
    # Expand shell variables (default true)
    PROC0.expand=true

## Preprocesses and Removeprocesses

Preproccesses and removeprocesses are identical except there is no BLOCK.
META processes are defined via db.pre.process and db.remove.process properties

# Env variables

The following env variables are available in executed scripts

        dbname: bank name
        datadir: root directory for all production directories
        offlinedir: temporary directory
        dirversion: production directory for the bank containing all versions already 
                    downloaded and the future version. 
        #DEPRECATED remotedir: remote server directory
        noextract: Boolean telling whether the downloaded files are extracted
        #DEPRECATED localfiles: downloaded files that will be available during production
        #DEPRECATED remotefiles: regular expression for downloaded files
        mailadmin: administration mail
        mailsmtp: smtp server for sending mail
        localrelease: directory of the release in dirversion
        remoterelease: version number (available only for post­processes)
        removedrelease: removed version number (available only for remove processes)
        ...source: in case of virtual bank, path to the dependant bank (genbanksource if 
        depends on genbank)