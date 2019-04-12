# Low-level grammar categories
The leaves of the generated syntactic tree will defines parts of speech of word. So that first level will always look like this:
```
Tom <- Noun
saw <- Verb
the <- Article
nice <- Adjective
girl <- Noun
```
These POSes can be united to some low-level grammar categories. For example, "хотіти бути" phrase consists of two verbs, but they can be considered as the predicate. Here's the full list of such categories.

| Name | Code | Ukrainian name | Description |
| --- | --- | --- | --- |
| Subject | `SBJ` | Підмет | Defines the entity, which is performing some action or have some property. |
| Predicate | `PRD` | Присудок | The word which defines the action of subject (and sometimes its property). |
| Modifier | `MDF` | Означення | Assign some property to subject (usually expressed with adjective). |
| Adverbial | `ADV` | Обставина | Represents conditions of existing or performing of smth. |
| Object | `OBJ` | Додаток | Defines the entity that is acted upon by the subject. |

# Middle-level grammar categories
Middle-level categories are those which can produce basic low-level ones. Here's the list of them and some suggestions for their structure.

| Name | Code | Ukrainian name | Structure
| --- | --- | --- | --- |
| Entity group | `ENT` | Група сутності | Includes the subject and its modifiers. |
| Verbial group | `ACT` | Група дієслова | Includes entity group and actions it's performing. |