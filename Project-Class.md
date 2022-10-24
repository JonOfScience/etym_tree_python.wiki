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
## SettingsIOService Tests: SIO (./tests/test_settings_io_service.py)

### SettingsIOService - Instantiation Tests - SIO-IST