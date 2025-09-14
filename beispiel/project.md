# Wetterstation

Das beliebte Beispiel einer Wetterstation.

## Ansichten

### Kontextabgrenzung

```mermaid
flowchart LR
    Benutzer --> Wetterstation
```


### Klassendiagramm

```mermaid
classDiagram
    class SerialTemperatureDriver{
        +float read()
    }
    class SerialWindspeedDriver{
        +float currentWindspeed()
    }
```

### Sequenzdiagramm

```mermaid
sequenceDiagram
    Main->>Wetterstation: Weatherstation()
    activate Wetterstation
    Wetterstation->>Sensor: read()
    activate Sensor
    Sensor->>Wetterstation: return value
    deactivate Sensor
    Wetterstation->>Console: print()
    deactivate Wetterstation
```
