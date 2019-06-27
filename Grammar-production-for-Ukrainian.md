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
| Modifier | `MDF` | Означення | Assign some property to subject (usually expressed with an adjective). |
| Adverbial | `ADV` | Обставина | Represents conditions of existing or performing of smth. |
| Object | `OBJ` | Додаток | Defines the entity that is acted upon by the subject. |

# Middle-level grammar categories
Middle-level categories are those which can produce basic low-level ones. Here's the list of them and some suggestions for their structure.

| Name | Code | Ukrainian name | Structure |
| --- | --- | --- | --- |
| Subject group | `SBJ` | Група підмета | Subject of the sentence and the set of related modifiers. Is unique for every sentence. The noun produced by this category is the subject while all other are objects. |
| Predicate group | `PRD` | Група присудка | Predicate of the sentence and the set of related adverbials. Is unique for every sentence. The verb produced by this category is the predicate. |
| Entity group | `ENT` | Група сутності | Noun and the set of related modifiers. |
| Verbial group | `ACT` | Група дієслова | Verb and the set of related adverbials. |
| Modifier | `MOD` | Означення | A group of related adjectives or/and determiners. |
| Adverbial | `ADV` | Обставина | A group of related adverbs or a combination of adposition and entity. |

# High-level grammar categories
Every sentence might be split to subsentences. These are "high-level entities". Here's the list of possible entities.

| Name | Code | Ukrainian name | Description
| --- | --- | --- | --- |
| Sentence | `S` | Речення | The most general entity, which represents the sentence itself. |
| Compound sentence w/ conjunctions | `CQS` | Складносурядне речення | A compound sentence, which consists of two or more independent simple sentences connected by conjunctions. |
| Compound sentence w/  no conjunctions  | `NCS` | Безсполучникове речення | A compound sentence, which consists of two or more independent simple sentences without any conjunctions. |
| Complex sentence | `SBS` | Складнопідрядне речення | A sentence, which consists of a main and subordinate clause. |