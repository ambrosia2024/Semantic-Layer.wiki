# AMBROSIA workflow ontology integration

The AMBROSIA core ontology has been extended with a workflow layer under the namespace:

```turtle
@prefix ambwf: <https://w3id.org/ambrosia/workflow#> .
```

The extension is integrated directly into `ambrosia-ontology.ttl`. It is not represented as a separate imported ontology module.

## What was introduced

The new workflow layer adds an explicit representation of the computational job that connects a dashboard request to model execution and generated observations. It fills the gap between the existing request/model/result semantics and the backend execution logic.

Conceptually, the extension distinguishes three levels:

1. **Analytical task** — what the platform is being asked to answer.
2. **Workflow plan** — how such a task can be realised computationally.
3. **Workflow execution** — what was actually run for a concrete user request.

This makes it possible to represent not only which model is applicable, but also which execution plan was used, which steps were performed, how data flowed between them, what status the job had, and which semantic observations were produced.

## Analytical tasks

The ontology now defines `ambwf:AnalyticalTask` as a SKOS-based representation of platform-level analytical questions.

The current task concepts are:

```turtle
ambwf:ToxinConcentrationTask
ambwf:GrowthAUCTask
ambwf:PathogenPrevalenceTask
```

Each analytical task can declare the observed property it primarily produces via:

```turtle
ambwf:hasPrimaryObservedProperty
```

and optional additional quantities via:

```turtle
ambwf:hasSecondaryObservedProperty
```

This avoids overloading the existing AMBROSIA model-output mapping property and keeps task-level intent separate from model-level output mappings.

## Workflow plans

The ontology introduces `ambwf:Workflow` as a reusable workflow plan. A workflow represents how an analytical task can be realised.

Important properties include:

```turtle
ambwf:realisesTask
ambwf:workflowVersion
ambwf:hasStep
ambwf:hasFirstStep
ambwf:nextStep
ambwf:stepOrder
```

A workflow is composed of `ambwf:WorkflowStep` instances. The step graph is represented through `ambwf:hasFirstStep` and `ambwf:nextStep`; `ambwf:stepOrder` is only a serialisation/display hint.

## Workflow step types

The following conceptual step types were introduced:

```turtle
ambwf:ModelStep
ambwf:ContextualisationStep
ambwf:SummarisationStep
ambwf:ComparisonStep
ambwf:LoopStep
```

Their intended roles are:

- `ambwf:ModelStep`: executes a predictive model.
- `ambwf:ContextualisationStep`: derives model-ready inputs from contextual data, such as region, time period, climate data, or reference datasets.
- `ambwf:SummarisationStep`: reduces an upstream output, for example a curve or time series, to a simpler quantity.
- `ambwf:ComparisonStep`: compares homogeneous values, for example baseline versus future scenario.
- `ambwf:LoopStep`: represents repeated execution patterns such as Monte Carlo or sensitivity-analysis workflows.

Model steps are linked to existing AMBROSIA predictive model resources via:

```turtle
ambwf:executesModel
```

The range of this property is `amblink:PredictiveModel`, so the workflow layer builds on the existing model-linking semantics instead of replacing them.

## Data flow between steps

The ontology introduces `ambwf:DataFlow` as a workflow-internal entity for representing directed connections between producing and consuming steps.

Important properties include:

```turtle
ambwf:hasDataFlow
ambwf:fromStep
ambwf:toStep
ambwf:fromOutputParameter
ambwf:toInputParameter
```

`ambwf:DataFlow` is modelled as a workflow-level provenance entity and is not made a subclass of `amblink:ModelLink`. This keeps static model-linking semantics separate from workflow-internal step wiring.

## Step input bindings

Not every input to a workflow step comes from another step. Some values originate from the user request, from controlled concepts, or from constants.

This is represented by:

```turtle
ambwf:StepInputBinding
```

with properties such as:

```turtle
ambwf:hasStepInputBinding
ambwf:bindsParameter
ambwf:fromRequestProperty
ambwf:fromConcept
ambwf:constantValue
```

The important modelling decision is that user-request bindings are URI-based via `ambwf:fromRequestProperty`, rather than relying only on fragile string field names. This allows bindings to point directly to existing request properties such as `ambdash:hasCrop`, `ambdash:hasPathogen`, `ambdash:hasNUTSRegion`, or time-selection properties.

## Workflow executions

The ontology introduces execution-level classes for concrete backend runs:

```turtle
ambwf:WorkflowExecution
ambwf:StepExecution
```

Both are modelled as `prov:Activity` subclasses.

A workflow execution can be connected to:

```turtle
ambwf:executesWorkflow
ambwf:forUserRequest
ambwf:producedObservation
```

The execution-to-plan and execution-to-request links are modelled as subproperties of `prov:used`, because the workflow plan and the user request are entities used by the execution, not activities that informed it.

A step execution can be connected to:

```turtle
ambwf:executesStep
ambwf:partOfExecution
ambwf:usedInputValue
ambwf:producedOutputValue
```

This allows the backend to record which workflow step was executed, which workflow execution it belonged to, which values were used, and which outputs were produced.

## Execution status and timing

The workflow layer introduces a controlled execution-status scheme:

```turtle
ambwf:ExecutionStatusScheme
ambwf:Pending
ambwf:Running
ambwf:Succeeded
ambwf:Failed
ambwf:Cancelled
```

Statuses are represented as SKOS concepts and attached using:

```turtle
ambwf:hasStatus
```

Execution timing is represented using:

```turtle
ambwf:startedAt
ambwf:endedAt
```

These are aligned with PROV timing properties.

## Relationship to the existing AMBROSIA ontology

The workflow extension does not replace the existing AMBROSIA request, model-linking, parameter-mapping, or observation/result semantics.

Instead, it adds the missing orchestration layer:

```text
ambdash:UserRequest
    → ambwf:WorkflowExecution
    → ambwf:StepExecution(s)
    → amobs:AmbrosiaObservation
```

The existing `amblink:InputMapping` and `amblink:OutputMapping` remain responsible for static model-level semantics: what a model expects and what it produces.

The new `ambwf:StepInputBinding` and `ambwf:DataFlow` describe workflow-specific wiring: how a particular workflow supplies values to steps and how outputs from one step become inputs to another.

This separation keeps model semantics reusable across workflows while allowing the backend to represent concrete computational jobs.
