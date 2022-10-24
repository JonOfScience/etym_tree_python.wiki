# Project Class

## Description:


## Class Diagram

```mermaid
classDiagram
class Project{
 +str name
 +str filename
 +list_lexicons() list~Lexicon~
 +find_lexicon_by_id(identifier: str) Lexicon
 +store()
}
```
## Project Tests: PRJ (./tests/test_project.py)

### Project - Instantiation Tests - PRJ-IST

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| PRJ-IST-00 | Happy | Instantiates empty | ✔️ | ✔️
| PRJ-IST-01 | Happy | Empty instantiation adds default name | ✔️ | ✔️
| PRJ-IST-02 | Happy | Empty instantiation adds default output filename | ✔️ | ✔️
| PRJ-IST-03 | Happy | Empty instantiation adds blank Lexicon | ✔️ | ✔️
| PRJ-IST-04 | Happy | Instantiates using parameterised Settings | ✔️ | ✔️
| PRJ-IST-05 | Happy | Populated instantiation imports project name | ✔️ | ✔️

### Project - Lexicon Retrieval Tests - PRJ-LER

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| PRJ-LER-00 | Happy | It is possible to list all Lexicons  | ✔️ | ❌ |
| PRJ-LER-01 | Happy | It is possible to retrieve a Lexicon by ID  | ✔️ | ✔️ |

### Project - Lexicon Retrieval Tests - PRJ-STO

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| PRJ-STO-00 | Happy | It is possible to store a Project locally  | ✔️ | ✔️ |
| PRJ-STO-01 | Happy | Storing a Project Locally writes two files for an empty Project  | ✔️ | ✔️ |
| PRJ-STO-02 | Happy | Storing a Project Locally writes three files for a Project with two Lexicons | ✔️ | ❌ |
