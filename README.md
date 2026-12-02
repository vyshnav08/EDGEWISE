# EDGEWISE
### Privacy-Preserving Federated Edge Intelligence

> A federated edge-intelligence system examining collaborative model training across distributed clients while keeping raw training data local.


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

## 3. System architecture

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

## 4. Core components

| Component | Responsibility |
|---|---|
| Client simulator | Create multiple logical edge clients |
| Data partitioner | Split data into balanced and non-IID partitions |
| Local trainer | Train a model on each client's local data |
| Aggregator | Combine model updates using a documented baseline such as FedAvg |
| Experiment runner | Compare rounds, participation, and convergence |
| Evaluation | Compare global performance across data-partition scenarios |

## 5. Evaluation methodology

Experiments will compare centralised training with federated simulation under controlled data partitions. Planned measurements include model performance, communication-round count, client participation, and variation across clients. Any privacy claims will be carefully bounded: keeping raw data local does not by itself prove that model updates cannot leak information.

No experimental results are claimed yet.

## 6. Technology stack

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

## 8. Scope and design boundaries

EDGEWISE studies federated learning through a controlled software simulation of multiple clients. The main scope is local model training, exchange of model updates, aggregation using a baseline such as Federated Averaging (FedAvg), and comparison across centralised, balanced-client, and non-IID data settings.

The simulation does not represent every constraint of physical edge devices or real communication networks. Keeping raw data local is not, by itself, a formal privacy guarantee: model updates may still reveal information. Differential privacy, secure aggregation, device heterogeneity, unreliable connectivity, and real hardware deployment are outside the baseline scope unless separately implemented and evaluated.

---
*An exploration of distributed learning for resource-constrained and privacy-sensitive environments.*
