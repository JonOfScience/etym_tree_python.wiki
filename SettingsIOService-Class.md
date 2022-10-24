# SettingsIOService Class

## Description:


## Class Diagram

```mermaid
classDiagram
class SettingsIOService{
 +import_config(file_id: str) Any
 +export_config(file_id: str, settings_data: dict)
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

### SettingsIOService - Export Config Tests - SIO-EXC

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| SIO-EXC-00 | Happy | Calls Open to write an expected string given an object | :heavy_check_mark: | :heavy_check_mark:
| SIO-EXC-01 | Happy | Calls Open to write an empty string given an empty object | :heavy_check_mark: | :heavy_check_mark:
