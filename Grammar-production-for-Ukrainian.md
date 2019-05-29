# Low-level grammar categories
The leaves of the generated syntactic tree will define parts of speech of a word. So that first level will always look like this:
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
| Predicate | `PRD` | Присудок | The word which defines the action of the subject (and sometimes its property). |
| Modifier | `MDF` | Означення | Assign some property to subject (usually expressed with an adjective). |
| Adverbial | `ADV` | Обставина | Represents conditions of existing or performing of smth. |
| Object | `OBJ` | Додаток | Defines the entity that is acted upon by the subject. |

# Middle-level grammar categories
Middle-level categories are those which can produce basic low-level ones. Here's the list of them and some suggestions for their structure.

| Name | Code | Ukrainian name | Structure |
| --- | --- | --- | --- |
| Entity group | `ENT` | Група сутності | Includes the subject and its modifiers. |
| Verbial group | `ACT` | Група дієслова | Includes entity group and actions it's performing. |

# High-level grammar categories
Every sentence might be split to subsentences. These are "high-level entities". Here's the list of possible entities.

| Name | Code | Ukrainian name | Description
| --- | --- | --- | --- |
| Sentence | `S` | Речення | The most general entity, which represents the sentence itself. |
| Transgressive sentence | `TRG` | Дієприслівниковий зворот | Represents sentence with word related to some transgressive. |
| Participle sentence | `PTS` | Дієприкметниковий зворот | Represents sentence with word related to some participle. |
| Composite subsentence | `CMS` | Складнопідрядне речення | Subsentence, which insert additional info to parent sentence. In english it's "which" clauses. |