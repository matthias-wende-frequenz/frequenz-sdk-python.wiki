
```mermaid
graph LR;
    DispatchActor-->DecissionMaker;
    ComponentMetricActor-->DecissionMaker;
    DecissionMaker-->PowerManager;
    PowerManager-->MicroGridApi;
    MicroGridApi--backend-->Modbus
```