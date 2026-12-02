# EDGEWISE
### Privacy-Preserving Federated Edge Intelligence

> A proof-of-concept simulation exploring how multiple edge clients can collaboratively train a model while keeping their raw training data local.

**Status:** In design · Proof of concept planned

## 1. Problem

In a conventional centralised learning workflow, training data is collected in one place. For distributed IoT and edge environments, moving raw data from every device can be undesirable because of privacy, bandwidth, ownership, or connectivity constraints.

Federated learning offers an alternative: clients train locally and share model updates for aggregation. However, client data can be uneven, devices may contribute at different rates, and aggregation choices affect the final model.

EDGEWISE will study these trade-offs in a controlled simulation.

## 2. Project objectives

- Simulate multiple clients with separate local datasets.
- Train local model copies and aggregate their updates.
- Compare federated training with a centralised baseline.
- Study the effect of non-identically distributed client data.
- Track client participation and contribution in a transparent way.

## 3. Proposed architecture

```mermaid
flowchart TD
    A[Coordinator] --> B[Initial global model]
    B --> C1[Client 1 local training]
    B --> C2[Client 2 local training]
    B --> C3[Client N local training]
    C1 --> D[Model updates]
    C2 --> D
    C3 --> D
    D --> E[Aggregation]
    E --> F[Updated global model]
    F --> B
    F --> G[Evaluation]
```

## 4. Planned proof-of-concept features

| Component | Responsibility |
|---|---|
| Client simulator | Create multiple logical edge clients |
| Data partitioner | Split data into balanced and non-IID partitions |
| Local trainer | Train a model on each client's local data |
| Aggregator | Combine model updates using a documented baseline such as FedAvg |
| Experiment runner | Compare rounds, participation, and convergence |
| Evaluation | Compare global performance across data-partition scenarios |

## 5. Evaluation plan

Experiments will compare centralised training with federated simulation under controlled data partitions. Planned measurements include model performance, communication-round count, client participation, and variation across clients. Any privacy claims will be carefully bounded: keeping raw data local does not by itself prove that model updates cannot leak information.

No experimental results are claimed yet.

## 6. Proposed technology

- Python
- NumPy and pandas
- scikit-learn or PyTorch
- Matplotlib
- Jupyter notebooks

## 7. Roadmap

- [ ] Select a suitable dataset and baseline model
- [ ] Implement client data partitioning
- [ ] Build local training and update exchange
- [ ] Implement a baseline aggregation method
- [ ] Compare centralised and federated results
- [ ] Test balanced and non-IID client distributions
- [ ] Analyse client participation and limitations
- [ ] Document reproducible experiments

## 8. Scope and limitations

EDGEWISE begins as a simulation, not a deployment on physical IoT devices. It will not claim formal privacy guarantees unless a specific mechanism is implemented and evaluated. Real-world networking, device failures, and secure aggregation are possible future extensions.

## 9. Current state

This repository currently contains the project concept and planned methodology. Code and experimental evidence are pending.

---
*An exploration of distributed learning for resource-constrained and privacy-sensitive environments.*
