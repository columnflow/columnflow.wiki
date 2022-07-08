## Current task structure

```mermaid
graph TD
    classDef WF stroke: #83b, stroke-width: 3px
    classDef TODO fill: #f17925
    classDef DEC fill: #0aacfc

    GetDatasetLFNs(GetDatasetLFNs)
    CalibrateEvents(CalibrateEvents)
    SelectEvents(SelectEvents)
    MergeSelectionMasks(MergeSelectionMasks)
    MergeSelectionStats(MergeSelectionStats)
    CreateCutflowHistograms(CreateCutflowHistograms)
    ReduceEvents(ReduceEvents)
    MergeReductionStats(MergeReductionStats)
    MergeReducedEvents(MergedReducedEvents)
    ProduceColumns(ProduceColumns)
    PrepareMLEvents(PrepareMLEvents)
    MergeMLEvents(MergeMLEvents)
    MLTraining(MLTraining)
    MLEvaluation(MLEvaluation)
    CreateHistograms(CreateHistograms)
    MergeHistograms(MergeHistograms)
    MergeShiftedHistograms(MergeShiftedHistograms)
    PlotVariables(PlotVariables)
    PlotShiftedVariables(PlotShiftedVariables)
    PlotCutflow(PlotCutflow)
    WriteDatacards(WriteDatacards)

    TrainDataSwitch{Used in<br />training?}

    class CalibrateEvents WF
    class SelectEvents WF
    class ReduceEvents WF
    class MergeReducedEvents WF
    class ProduceColumns WF
    class CreateHistograms WF
    class MergeHistograms WF
    class MergeShiftedHistograms WF
    class PlotVariables WF
    class PlotShiftedVariables WF
    class PrepareMLEvents WF
    class MergeMLEvents WF
    class MLEvaluation WF
    class MergeSelectionMasks WF
    class CreateCutflowHistograms WF
    class PlotCutflow WF
    class WriteDatacards TODO
    class TrainDataSwitch DEC

    GetDatasetLFNs -- lfns --> SelectEvents
    GetDatasetLFNs -- lfns --> CalibrateEvents
    CalibrateEvents -. cols .-> SelectEvents
    SelectEvents == stats ==> MergeSelectionStats
    MergeSelectionStats -- stats --> MergeSelectionMasks
    SelectEvents == masks ==> MergeSelectionMasks
    SelectEvents == cols ==> MergeSelectionMasks
    MergeSelectionMasks -- masks --------> CreateCutflowHistograms
    CreateCutflowHistograms -- hists --> PlotCutflow
    SelectEvents -- masks --> ReduceEvents
    SelectEvents -- cols --> ReduceEvents
    GetDatasetLFNs --lfns--> ReduceEvents
    CalibrateEvents -. cols .-> ReduceEvents
    ReduceEvents == sizes ==> MergeReductionStats
    MergeReductionStats -- factors --> MergeReducedEvents
    ReduceEvents == events ==> MergeReducedEvents
    MergeReducedEvents -- events --> CreateHistograms
    MergeReducedEvents -- events --> ProduceColumns
    ProduceColumns -. cols .-> CreateHistograms
    MergeReducedEvents -- events --> TrainDataSwitch
    ProduceColumns -. cols .-> TrainDataSwitch
    TrainDataSwitch -- yes --> PrepareMLEvents
    TrainDataSwitch -- "in any<br />case" --> MLEvaluation
    PrepareMLEvents == folds ==> MergeMLEvents
    MergeMLEvents -- folds --> MLTraining
    MLTraining -- model --> MLEvaluation
    MLEvaluation -. cols .-> CreateHistograms
    CreateHistograms == hists ==> MergeHistograms
    MergeHistograms -- hist --> PlotVariables
    MergeHistograms == hists ==> MergeShiftedHistograms
    MergeShiftedHistograms -- hist --> PlotShiftedVariables
    MergeShiftedHistograms -- hist --> WriteDatacards

    subgraph Merging
        MergeSelectionStats
        MergeSelectionMasks
        MergeReductionStats
        MergeReducedEvents
    end

    subgraph ML
        PrepareMLEvents
        MergeMLEvents
        MLTraining
    end

    subgraph Plots
        PlotCutflow
        PlotVariables
        PlotShiftedVariables
    end

    subgraph Datacards
        WriteDatacards
    end

    subgraph Legend
        Task(Task) --> Workflow(Workflow)
        Workflow --> TODO(TODO)
        class TODO TODO
        class Workflow WF
        
        X0(X) --> D0{Decision}
        D0 -- yes --> Y0s(Y)
        D0 -- no --> Z0(Z)
        class D0 DEC

        X1(X) -- one<br />dep. ---> Y1(Y)
        X2(X) -. many<br />deps. ..-> Y2(Y)
        X3(X) == merges<br />many ===> Y3(Y)
    end
```