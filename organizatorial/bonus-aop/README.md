# Bonus AOP cache design

This lab report describes an aspect-oriented programming (AOP) method-cache design. The current
backend `develop` source has no cache package. Treat this folder as the submitted design, not a
supported runtime feature or evidence of a currently passing cache test suite.

## Design purpose

The design caches role and account lookups while invalidating authorization results after account
changes. It specifies cache annotations, transaction-aware eviction, cross-replica invalidation, and
protection against a stale load refilling a cache after eviction.

## Models

- [Cache structure](cache_class.mmd).
- [Cached call and replica invalidation](cache_sequence.mmd).
- [Stale-fill race](stale_fill_race.mmd).

The models include Caffeine caches, per-cache epochs, and database notification handling. Their
presence does not mean these components are deployed.

## Current implementation boundary

For implemented account and authorization behavior, read the
[backend security source](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/src/main/java/com/diseaseprediction/security)
and
[backend guides](https://github.com/Disease-Prediction-ASET26/disease-prediction-be/tree/develop/docs).
The implemented data-access aspects are documented in [MDD iteration 6](../mdd/iteration6/).

The [AI-use disclosure](../ai-use.md) retains the recorded tool attribution.
