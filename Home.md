Welcome to the bazaar wiki!

How to run bazaar/view

### 1. use pipe to generate input data

Here's how I am calling it with the default pipeline.
```
 ./run.sh --formatIn tsv --tsvValue 30 --tsvKey 0 -i FILENAME.tsv -o outdir
 ./run.sh --formatIn json --jsonValue text --jsonKey id -i FILENAME.json -o outdir
```
An example to manipulate the pipeline is in test.

You must manually create the outdir before launching it.

(It would be nice if this was automatic.)


### 2. use view to create search interface
 
```
git clone https://github.com/HazyResearch/bazaar.git --branch netj-view-scripts-cleanup
cd bazaar/view
rsync -av raiders4.stanford.edu:/lfs/local/0/netj/bazaar/view/data .

./0-setup.sh
./1-run.sh

# perhaps in a separate terminal,
./2-create-index.sh
(. env.sh && cd util && ./refresh-documents.py )
```
Then you should see docs showing up in http://localhost:3000/