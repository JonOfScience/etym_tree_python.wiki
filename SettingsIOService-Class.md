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
## SettingsIOService Tests: SIO (./tests/test_settings_io_service.py)

### SettingsIOService - Instantiation Tests - SIO-IST

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| SIO-IST-00 | Happy | Instantiates with a provided IOService | :heavy_check_mark: | :heavy_check_mark:
| SIO-IST-01 | Happy | Instantiates with a provided DataFormat | :heavy_check_mark: | :heavy_check_mark:
| SIO-IST-02 | Sad | Throws if IOService AND DataFormat are not supplied | :heavy_check_mark: | :heavy_check_mark:

### SettingsIOService - Import Config Tests - SIO-IMC

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| SIO-IMC-00 | Happy | Returns a deserialised object from a valid filename | :heavy_check_mark: | :heavy_check_mark:
