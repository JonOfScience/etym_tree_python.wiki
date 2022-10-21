IOService Class

## Description:
Carries out low level data IO operations.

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
## IOService Tests: IOS (./tests/test_io_service.py)

### IOService - Instantiation Tests: IOS-IST

```mermaid
sequenceDiagram
    actor Test
    participant IOService
    Test->>IOService: IOService(DataFormat, Serialiser, Deserialiser)
    rect rgb(200, 255, 150)
    IOService->>Test: IOService() instance
    end
```

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| IOS-IST-00 | Happy | Instantiates without specified format | :heavy_check_mark: | :heavy_check_mark:
| IOS-IST-01 | Happy | Instantiates with a recognised DataFormat | :heavy_check_mark: | :heavy_check_mark:
| IOS-IST-05 | Happy | Uses supplied Serialiser | :x: |
| IOS-IST-06 | Happy | Uses supplied Deserialiser | :x: |
</details>

### IOService Read Tests: IOS-RDF

```mermaid
sequenceDiagram
    actor Test
    participant IOService
    Test->>IOService: read(filename: str)
    rect rgb(200, 255, 150)
    IOService->>Test: file_data (00,01)
    end
```

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| IOS-RDF-00 | Happy | Reads data from file in UTF-8 | :heavy_check_mark: | :heavy_check_mark:
| IOS-RDF-01 | Sad | File doesn't exist | :heavy_check_mark: | :heavy_check_mark:
| IOS-RDF-02 | Bad | Incorrect file format | :x:

### IOService Serialise Object To String Tests: IOS-OTS

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| IOS-OTS-00 | Happy | Returns valid JSON string for an object | :heavy_check_mark: | :heavy_check_mark:
| IOS-OTS-01 | Sad | Returns empty string when object is empty  | :heavy_check_mark: | :heavy_check_mark:
| IOS-OTS-02 | Bad | Throws when None is passed | :heavy_check_mark: | :heavy_check_mark:

STATE TEST: IOService - Is JSON serialisation accurate? (IOS-OTS)

### IOService Deserialise String To Object Tests: IOS-STO

```mermaid
sequenceDiagram
    actor Test
    participant IOService
    Test->>IOService: deserialise_string_to_obj(serialised_string: str)
    rect rgb(200, 255, 150)
    IOService->>Test: deserialised_object ()
    end
```

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| IOS-STO-00 | Happy | Returns deserialised object from valid JSON string | :heavy_check_mark: | :heavy_check_mark:
| IOS-STO-01 | Sad | Returns empty when string is empty  | :heavy_check_mark: | :heavy_check_mark:
| IOS-STO-02 | Bad | Throws when None is passed | :heavy_check_mark: | :heavy_check_mark:

### IOService Tests - Deserialise Stored: IOS-DSS
Dependent on both IOS-RDF and ISO-STO

```mermaid
sequenceDiagram
    actor Test
    participant IOService
    Test->>IOService: deserialise_stored(filename: str)
    rect rgb(155, 255, 255)
    IOService->>IOService: read(filename: str) <br> IOS-RDF-00
    end
    
    rect rgb(155, 255, 255)
    IOService->>IOService: deserialise_string_to_obj(data) <br> IOS-STO-00
    end

    rect rgb(200, 200, 200)
    IOService->>Deserialiser: deserialise(data)
    end

    rect rgb(200, 200, 200)
    Deserialiser->>TypeDeserialiser: deserialise(data)
    end

    rect rgb(200, 200, 200)
    activate TypeDeserialiser
    Note over TypeDeserialiser: data to dict
    TypeDeserialiser->>Deserialiser: return dict
    end
    deactivate TypeDeserialiser

    rect rgb(155, 255, 255)
    Deserialiser->>IOService: return dict() <br> DES-DES-01
    end

    rect rgb(100, 200, 200)
    IOService->>Test: return dict () <br> DES-DSS-00
    end
```

| Label | Path | Description | Include? | Complete
|-|-|-|-|-|
| IOS-DSS-00 | Happy | Returns deserialised object from valid file | :heavy_check_mark: | :heavy_check_mark:
