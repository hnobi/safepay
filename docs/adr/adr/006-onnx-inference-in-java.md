# ADR-006: ONNX model inference inside the Java fraud service

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

The fraud model is trained in Python, but every payment requires a fraud
score, with a P95 latency target of less than 50 ms.

Running a separate Python service for inference introduces an additional
network hop, another potential point of failure and a separate runtime
to deploy, monitor and maintain.

## Options considered

1. **Python model server (FastAPI)** — Allows the model to be served
   directly using the same Python libraries used during training, but
   introduces network latency and additional operational overhead.
2. **ONNX Runtime inside the Java fraud service** — Allows the Java
   service to run inference locally, but requires the trained model and
   its preprocessing steps to be compatible with ONNX.

## Decision

Train the fraud model in Python and export it to ONNX format, including
the preprocessing steps to ensure consistency between training and
inference.

Load the exported model into the Java fraud service using ONNX Runtime
and perform inference locally for each payment.

## Consequences

### Benefits

- Eliminates the network hop to a separate model server.
- Reduces latency and the number of potential failure points in the
  payment request path.
- Only one runtime (the JVM) to deploy, monitor and scale in the payment
  request path.

### Trade-offs

- Models and preprocessing steps must be compatible with ONNX.
- Model versioning, compatibility checks and rollback procedures must
  be managed explicitly.
- Inference shares CPU and memory resources with the fraud service.
- Activating a new model requires a fraud-service reload or redeploy,
    rather than updating a separate model server independently.

### Follow-up

- Implement a model registry with version tracking and checksum
  validation.
- Introduce parity tests using a fixed set of reference inputs
  (golden vectors) to verify that Python and Java produce equivalent
  fraud scores within an acceptable tolerance.
- Run new model versions in shadow mode to compare their predictions
  against the active model without affecting payment decisions.
- Benchmark inference latency under production-like workloads to
  validate the P95 target.