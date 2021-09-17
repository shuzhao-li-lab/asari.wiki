`python3 -m asari.main /Users/shuzhao/li.projects/asari/T03`

On first run, change in algorithm.py:

`INIT_DFDB = DB_to_DF( extend_DB1(DB_1) )`

`#INIT_DFDB = tsv2refDB('hot_db.tsv')`

## To start a Docker run using Jupyter Notebook:

`docker run -v /Users/shuzhao/play/asari_test:/home/jovyan -p 8888:8888 jupyter/scipy-notebook`