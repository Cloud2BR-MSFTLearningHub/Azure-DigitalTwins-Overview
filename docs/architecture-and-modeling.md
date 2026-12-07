# Architecture and modeling

Azure Digital Twins represents a physical environment as a graph. A model defines what a kind of entity can contain; a twin is a running instance of that model; relationships describe how twins connect.

<img width="900" alt="Azure Digital Twins sample solution architecture" src="https://github.com/user-attachments/assets/349ae79a-0d1f-4912-9e17-d2bfe3616f2d" />

## Core building blocks

| Building block | Purpose in the warehouse sample |
| --- | --- |
| DTDL model | Defines the schema for a warehouse, zone, shelf, sensor, or robot. |
| Digital twin | Holds the current state of one physical or logical entity. |
| Relationship | Connects twins, such as a warehouse containing a zone. |
| Telemetry | An application can emit telemetry events; DTDL telemetry declarations do not store twin state. |
| Event route | Sends change notifications to downstream services. |

## Warehouse model graph

The repository includes five DTDL v2 models under [models/](https://github.com/Cloud2BR-MSFTLearningHub/Azure-DigitalTwins-Overview/tree/main/models). The robot model contains commands that Azure Digital Twins does not support, and Zone and Shelf reference each other. Correct and validate the models and the scripts' individual upload approach before registration.

```mermaid
flowchart TD
    Warehouse[Warehouse] -->|contains| ZoneA[Zone]
    Warehouse -->|contains| ZoneB[Zone]
    ZoneA -->|contains| Shelf[Shelf]
    Shelf -->|hasSensor| Sensor[Sensor]
```

| Model | Example state | Primary signals |
| --- | --- | --- |
| Warehouse | Name and location | Relationships to zones |
| Zone | Operational area | Relationships to shelves, sensors, and robots |
| Shelf | Capacity, `itemCount`, and identity | `loadPercentage` telemetry declaration |
| Sensor | Type and identity | `reading` telemetry declaration |
| Robot | Robot identity and `batteryLevel` property | `position` and `speed` telemetry declarations; commands must be removed for Azure Digital Twins |

## DTDL design guidance

1. Model stable domain concepts, not individual telemetry messages.
2. Use properties for stored twin state. Applications can separately emit telemetry events.
3. Use relationships to express graph navigation, such as zone-to-shelf or shelf-to-sensor.
4. Use versioned model identifiers and assess model changes for compatibility.
5. Give twins predictable identifiers so operational queries and automation are repeatable.

!!! tip
    Azure Digital Twins supports DTDL v2 and v3; Microsoft recommends v3 for new models. Explorer has limited v3 support and cannot import v3 models. See [model guidance](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-models).

## Model registration order

The scripts attempt individual uploads in warehouse-first order. Because the models contain cyclic references and unsupported commands, do not assume those uploads succeed. Correct the model set and review [model management](https://learn.microsoft.com/en-us/azure/digital-twins/how-to-manage-model) before registering it.

For a complete warehouse setup, continue to [Warehouse deployment](warehouse-deployment.md).