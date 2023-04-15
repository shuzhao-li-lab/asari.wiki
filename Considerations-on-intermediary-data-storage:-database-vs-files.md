Currently, asari uses Python pickle files to store mass tracks per samples, and these pickle files are purged afterwards.
The disk requirement goes up with the number of samples. If one sample pickle is 50 MB, 200 samples require 10 GB temporary storage. 
This does not justify using database in asari for storing intermediary files.

## Reasons to keep the intermediary files?
Asari uses the composite map for inspection of features, which does not store individual samples.
Technically, it's feasible to keep the pickle files and asari has an argument to do so. 
The only reason to keep them is inspection of mass tracks, for which example notebooks are provided.
This is not a strong reason as the composite map should be adequate.

## How about the composite map?
The asari dashboard reads the pickle files now. In future development of data navigation tools, the information should be ported to a database.

## Annotation databases?
The default data processing uses HMDB and PubChemLite, after khipu construction of empirical compounds.
In general, annotation should be decoupled rom core asari functions.

## Which database? Mongo, SQL, SQLite?
SQLite3 has no problem in the size of data, but it's not good at parallel processing, thus not considered in intermediary processes.
This question for future decisions on server versions and navigation tools.
```
# notes
    # start SQLite database
    # self.cursor = connect_sqlite_db(self.parameters['project_name'])
    # if self.number_of_samples > NNN:
    #      finish in memory first
    # else:
    #      start DB after init

    #self.database_name =  os.path.join(self.parameters['outdir'], parameters['project_name'] + '_db.sqlite')
    #self.cursor = connect_sqlite_db(self.database_name)
```


