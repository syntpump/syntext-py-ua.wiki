In order to cope with large amount of rules (and other data), we need to have some program that can do versioning control. All the approaches and packages proposed on [stackoverflow](https://stackoverflow.com/questions/4185105/ways-to-implement-data-versioning-in-mongodb) and other resources actually modifies document's structure adding `version` or `date` field to it. It's unacceptable for us since we are storing data which structure cannot be changed without breaking parsing somewhere. The idea is to create GIT-like versioning control for MongoDB, which will deal with collections like with different versions of one or more branches. It's not needed to remember all the graph of network, all we need is just merging, clonning, etc. methods for existing collections.

# Expected features

## Collections naming
For now following system are used: `temp_{marker}_{timestamp}`. Here `{marker}` is some number which determines which type of data the given collection contains. `{timestamp}` are being added automatically after collection creating in `DB` class. We use the following markers:

| Number| Name | Description |
| --- | --- | --- |
| 0 | XPOSTRAIN | Rules from training POS recognition. |
| 1 | XPOSTRAIN_KEEP | Rules which degrade POS recognition at all but must be saved for some reason. |
| 10 | EMENDPOS | Rules for `ctx19` module (contextual correcting processor). |
| 11 | EMENDPOS_KEEP | The same data which must be conserved. |
| 20 | SYNTEXTRACT | Rules for syntactic processor (format is unexplained yet.) |
| 21 | SYNTEXTRACT_KEEP | The same story. |
| 90 | TEMPORARY | Any other data used for temporary processing (on localhost, for example). |

For stable collections we can use some constant name like `xpostraindata`, or something like that.

*No suggestions here yet.*

## Clonning collections
This will create clone of the entire collection with copying data from the old one to new. The new collection get the new timestamp but the same marker.

## Overwriting collections
This will overwrite all documents from collection `A` with the same documents from collection `B`, assumming we have a field to find correspondings. Fields from docs of `A` will be replaces with fields from `B`, if such exists.  
To cut the long story:
```python
for doc in A:
    doc = {**doc, **findCorrespond(doc, comparing_field)}
```

## Partial overwriting collections
This works just like overwriting, but with using some method to create merged document from `A[...]` and `B[...]`. For example, we can use some priority coefficient to select fields from more important document. **Add rectifications here in case you have any ideas.**