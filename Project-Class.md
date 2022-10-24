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
| PRJ-IST-00 | Happy | Instantiates empty | ✔️ | ❌ 
