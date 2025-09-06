## 1 What a **model registry** is

A **model registry** is a centralized place to **store, version, and manage ML models** in an organization. It provides features like:

* **Versioning:** Keep track of every model version (e.g., `v1`, `v2`, `v3`)
* **Stages / Lifecycle:** Promote a model through stages like `Staging → Production → Archived`
* **Approval workflows:** Control which models are allowed for production deployment
* **Annotations / Metadata:** Store metrics, tags, notes, or model lineage
* **Centralized serving:** Serve registered models without manually picking a run ID

**Examples of registries:**

* **MLflow Model Registry** (native)
* **SageMaker Model Registry** (AWS)
* **Vertex AI Model Registry** (GCP)
* **Azure ML Model Registry**
* **Databricks Model Registry** (built on MLflow)


---

## 2 How it’s done in companies

* The workflow often looks like this:

```
Developer trains model → logs it to MLflow
            │
            ▼
Data science team reviews metrics → registers model in Registry
            │
            ▼
Ops / MLOps team promotes model to Production stage → serves via REST or batch inference
```

* This way, **everyone in the org sees the same model versions**, and you avoid manually picking the “best run” every time.
