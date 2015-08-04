Welcome to the bazaar wiki!

How to run bazaar/view

# 1. use pipe to generate input data


# 2. use view to create search interface
 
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
