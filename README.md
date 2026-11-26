# Gridcounterfactual

> Status: concept repository - future work

Simulation of coupled energy assets, networks, and distributed controls.

## Objective

Model how interconnected energy and communication systems respond to outages, changing demand, delay, and degradation.

## Proposed scope

- Represent assets, controls, and network dependencies
- Run deterministic discrete-event scenarios
- Inject failures and communication constraints
- Compare resilience and recovery strategies

## Technical direction

Discrete-event simulation, Seastar, lwIP, and forecasting models.

The technologies above are candidates, not commitments. Selection will follow evidence from the smallest useful prototype.

## Open questions

- What observable result would make the first prototype useful?
- Which assumptions need controlled experiments before implementation?
- What independent oracle can determine whether an experiment succeeded?
- What is the smallest reproducible dataset or workload?

## Repository status

This repository reserves the project identity and records the initial concept. It contains no production implementation, published roadmap, or stable API.
