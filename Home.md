Current and planned task structure:

```mermaid
  graph TD;
      A-->B;
      A-->C;
      B-->D;
      C-->D;
```

```mermaid
flowchart TD
    A(GetDatasetLFNs)
    B(CalibrateEvents)
    C(SelectEvents)
    D(ReduceEvents)
    E(CreateHistograms)
    F(MergeHistograms)
    G(Plots)
    H(CreatePUWeights)
    I(SplitEvents)
    J(MLTraining)
    K(MLEvaluation)
    L(MergeShiftedHistograms)
    M(PlotShifts)

    classDef TODO stroke:#f66,stroke-width:2px,stroke-dasharray: 5 5
    class H TODO
    class I TODO
    class J TODO
    class K TODO

    A --> B
    B --> C
    A --> C
    C --> D
    A --> D
    B --> D
    D --> E
    E --> F
    F --> G
    D --> H
    H --> E
    D --> I
    I --> J
    J --> K
    I --> K
    K --> E
    F --> L
    L --> M
```