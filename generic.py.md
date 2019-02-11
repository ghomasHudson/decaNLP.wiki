torchtext/text/datasets/generic.py contains dataset loaders for the 10 decanlp tasks.

util.py calls the `.split()` classmethod of the chosen dataset.

# Downloading the datasets
Each dataset must have 3 class variables:
```python
urls = ['url1','url2',...]
name = 'the directory under args.data to create'
dirname = 'dir at args.data/name/HERE to extract file to' #can be empty str
```


The `.split()` methods calls `cls.download(root)`:
```python
path = cls.download(root)
```
This downloads the dataset and unzips it based on the 3 variables set above. 

## Example
```python
urls = ['http://www.example.com/sentiment.zip']
name = 'sentiment'
dirname = 'sent_1.0'
```
e.g the above would download a zip file from http://www.example.com/sentiment.zip and extract it to the structure:
```
.data
 └─sentiment
    ├─ sent_1.0
    │  └─ extractedContents.jsonl
    └─ sentiment.zip
```

# cache_splits
Next, `.cache_splits()` is called which usually create `train.jsonl`, `test.jsonl` and `validation.jsonl` files from the main dataset files. This often involves task-specific logic.

# static init
Finally, for each split (train, validation, test), the `__init__` method of the class (`cls`) is called:
```python
train_data = None if train is None else cls(os.path.join(f'{train}.jsonl',..))
test_data = None if test is None else cls(os.path.join(f'{test}.jsonl',..))
#etc...
```

The init method checks whether a `.cache` exists (in which case it is simply reloaded).

If not, the file given (`path` e.g. `train.jsonl`) will be opened and processed. 

Eventually `ex = data.Example.formlist([context, question, answer,...])` is called for each data point. This is then cached for next time.