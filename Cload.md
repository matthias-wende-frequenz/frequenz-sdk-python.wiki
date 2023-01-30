```mermaid
graph LR;
    PriceForecastActor-->DecisionMaking;
    DecisionMaking-- gRPC dispatch API -->DispatchToEdge;
```