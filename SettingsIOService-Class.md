# SettingsIOService Class

## Description:


## Class Diagram

```mermaid
classDiagram
class IOService{
 +enum data_format 
 +read(filename: str) Any
 +store(filename: str, data: Any) None
 +serialise_obj_to_string(obj: Any) str
 +deserialise_string_to_obj(string: str) Any
 +serialise_and_store(obj: Any, filename: str) None
 +deserialise_stored(filename: str) None
}
```
## Tests: IOS (./tests/test_io_service.py)

### IOService - Instantiation Tests: IOS-IST