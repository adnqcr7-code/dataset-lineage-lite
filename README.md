# Dataset Lineage Lite

A small, dependency-light model for recording how datasets are produced, transformed, and exported. It is designed for local-first analytics tools that need provenance without adopting a full catalog platform.

## Core model

A lineage graph contains datasets, operations, and edges. Each operation records its input identifiers, output identifiers, code or configuration version, and execution timestamp. The model supports answering two practical questions: “What changed this dataset?” and “Which outputs depend on this source?”

## Scope

This repository is a reference implementation and vocabulary, not a hosted service. It favors append-only events, deterministic identifiers, and portable JSON so lineage can be stored beside a local dataset or committed to a project.
