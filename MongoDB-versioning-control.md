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

## Store versioning history
We will not save "commiting" history, these changes will be seen after comparing collections.

All the info about collections are stored in `datainfo` collection. Let its documents have the following structure:

| Field name | Type | Description |
| --- | --- | --- |
| `name` | `string` | Name of the collection in database |
| `marker` | `int` | Marker which determines the data stored in this collection |
| `parents`* | `array` of `string` | Should contain name of fathers if this collection was created as the result of merging |
| `sibling`* | `string` | Should contain name of sibling if this collection is a clone of another one |

Stable collections will not have `*`-marked fields as it don't have any parents or siblings.

So, if we have this info, we will be able to create a full graph of network.

## Clonning collections
This will create clone of the entire collection with copying data from the old one to new. The new collection get the new timestamp but the same marker.

After clonning info about new collection in `datainfo` will have `sibling` property. Here's the pseudocode of scenario of the clonning:
```
let A be one of the collections
let B = copy of A
datainfo[B][sibling] = A.name
```

## Overwriting collections
This will overwrite all documents from collection `A` with the same documents from collection `B`, assumming we have a field to find correspondings. Fields from docs of `A` will be replaces with fields from `B`, if such exists.  
To cut the long story:
```python
for doc in A:
    doc = {**doc, **findCorrespond(doc, comparing_field)}
```

Info in `datainfo` will have `parents` field. Here's the scenario:
```
let A, B be collections
let C = overwrite A with B
datainfo[C][parents] = [A, B]
```

## Partial overwriting collections
This works just like overwriting, but with using some method to create merged document from `A[...]` and `B[...]`. For example, we can use some priority coefficient to select fields from more important document. **Add rectifications here in case you have any ideas.**

Scenario is the same as in collections overwriting.

## Merging two collections
Here user can set a scenario for each type to deal with. For example:

| Type | Type in BSON | Available actions |
| --- | --- | --- |
| String | `string` | Concatenate or inline function `str f(str a, str b)` |
| Dictionary | `object` | Update common keys, merge keys or inline function `dict f(dict a, dict b)` |
| Numbers | `double`, `bool`, `int`, `long` | Calculate by inline function given as `int f(int a, int b)` + bultin `average` and binary functions |
| Arrays | `array` | Calculate by inline function returning some value or new array; if the new function just returns some value, it should have the same type as the items of merging arrays (for example, `int[] A` and `int[] B` becomes `int merged`); concatenate arrays |
| Timestamp | `timestamp` | Calculate by inline function `int f(int a, int b)` or replace with the current timestamp |

Furthermore, some other actions for each type must be available:

| Name | Draft function name | Description |
| --- | --- | --- |
| Prefer original data | `preferA(a, b)` | Skip data where it needs to be overwritten |
| Prefer merging data | `preferB(a, b)` | Always overwrite data |
| Replace with new | `replaceWith(what)` | Replace data with `what` parameter in case of conflicts |
| Delete conflicts | `returnNothing()` | Delete common keys |

Scenario is the same as in collections overwriting.

## Merging more than two collections
Multimerging should not be implemented as it's not that simple, but it still can be done by merging two collections:
```
collection A, B, C, D
AB = A merge B
ABC = AB merge C
ABCD = ABC merge D
```