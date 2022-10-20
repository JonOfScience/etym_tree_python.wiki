# Word

## Description:
The smallest element of a Lexicon. A single translated word.

## Class Diagram

```mermaid
classDiagram
class Word{
 -Dict _data
 +find_data_on(field_name: str) Any
 +set_field_to(field_name: str, new_value: Any) None
 +data_for_export() Dict
}
```

## Recognised Fields

| Field Name | Intended Type | Initial Value |
|-|-|-|
| "translated_word" | str | new_garbage_string()
| "translated_word_components" | enum | None
| "in_language_components" | | None
| "etymological_symbology" | | None
| "compiled_symbology" | | None
| "symbol_mapping" | | None
| "symbol_selection" | | None
| "symbol_pattern_selected" | | None
| "rules_applied" | | None
| "in_language_word" | str | None
| "version_history" | | None
| "has_been_modified_since_last_resolve" | bool | None
| "has_modified_ancestor" | bool | None


## Word Tests: WRD (./tests/test_lexicon.py)

### Word - Instantiation Tests - WRD-IST

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| WRD-IST-00 | Happy | Instantiates empty       | :heavy_check_mark: | :heavy_check_mark:
| WRD_IST_01 | Happy | Merges in parameter data | :heavy_check_mark: | :heavy_check_mark:
</details>

### Word - Data I/O Tests - WRD-DIO

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| WRD-DIO-00 | Happy | Returns internal data accurately | :heavy_check_mark: | :heavy_check_mark:
