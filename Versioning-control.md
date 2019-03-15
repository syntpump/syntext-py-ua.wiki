In order to cope with large amount of rules (and other data), we need to have some program that can do versioning control. All the approaches and packages proposed on [stackoverflow](https://stackoverflow.com/questions/4185105/ways-to-implement-data-versioning-in-mongodb) and other resources actually modifies document's structure adding `version` or `date` field to it. It's unacceptable for us since we are storing data which cannot be changed. The idea is to create GIT-like versioning control for MongoDB, which will deal with collections like with different versions of one or more branches. It's not needed to remember all the graph of network, all we need is just merging, clonning, etc. methods for existing collections.

# Expected features

## Collections naming
...

## Clonning collection
This will create clone of the entire collection.

## Overwriting collection
This will overwrite all documents from collection `A` with the same documents from collection `B`, assumming we have a field to find correspondings. Fields from docs of `A` will be replaces with fields from `B`, if such exists.  
To cut the long story:
```python
for doc in A:
    doc = {**doc, **findCorrespond(doc, comparing_field)}
```

## Merging collection
This works just like overwriting, but with using some method to create merged document from `A[...]` and `B[...]`. For example, we can use some priority coefficient to select fields from more important document. *Add rectifications here, in case you have any ideas.*