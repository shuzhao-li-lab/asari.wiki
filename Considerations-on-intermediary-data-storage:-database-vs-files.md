Currently, asari uses Python pickle files to store mass tracks per samples, and these pickle files are purged afterwards.
The disk requirement goes up with the number of samples. If one sample pickle is 50 MB, 200 samples require 10 GB temporary storage. 
This does not justify using database in asari for storing intermediary files.

## Reasons to keep the intermediary files?
Asari uses the composite map for inspection of features, which does not store individual samples.
Technically, it's feasible to keep the pickle files and asari has an argument to do so. 
The only reason to keep them is inspection of mass tracks, for which example notebooks are provided.
This is not a strong reason as the composite map should be adequate.

Mass tracks can be the intermediary files to save space for large projects.

Is the XIC function in newer [ThermoRawFileParser](https://github.com/compomics/ThermoRawFileParser) useful to us?

## How about the composite map?
The asari dashboard reads the pickle files now. In future development of data navigation tools, the information should be ported to a database.

## Annotation databases?
The default data processing uses HMDB and PubChemLite, after khipu construction of empirical compounds.
In general, annotation should be decoupled from core asari functions.


