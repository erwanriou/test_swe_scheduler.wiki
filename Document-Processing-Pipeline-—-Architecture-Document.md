# Document Processing Pipeline — Architecture Document

## Context and Goals

The application allows customers to upload **folders containing hundreds to thousands of documents** and then runs an **asynchronous preprocessing pipeline** to detect potential duplicates prior to later AI analysis (out of scope here).

Target constraints from the brief:
- Customers with up to **100 projects**
- Projects with up to **1000 documents**
- Documents up to **500MB**
- Multiple concurrent uploads per customer
- Secure access & storage
- Async deduplication pipeline
- Status tracking of upload + processing

This repository implements a simplified but production-oriented version focused on:
- Backend services architecture (not frontend polish)
- GCS upload flow using **signed URLs**
- Event-driven async processing using **NATS JetStream**
- Mongo persistence for state tracking
- Kubernetes local deployment via minikube + skaffold

If any detail seems ambiguous, the **monorepo layout and submodules** reflect the separation of responsibilities and shared contracts.

---

## High-Level Architecture

### Services

The system is split into three backend services:

### 1. Uploader Service
Responsible for the upload lifecycle:
- Creates **Projects** and **Batches**
- Creates **Documents**
- Generates **GCS signed upload URLs**
- Confirms uploads by verifying metadata in GCS
- Emits domain events for downstream services

### 2. Scheduler Service
Responsible for asynchronous processing:
- Periodically scans batches in `FINALIZING`
- Retrieves file hashes from GCS metadata
- Detects duplicate documents
- Updates document and batch statuses
- Emits processing and notification events

### 3. Notifier Service
Responsible for user-facing notifications:
- Listens to notification events
- Persists notifications in database
- Designed to later support email, push, or webhook delivery

---

## Core Infrastructure Components

- **Google Cloud Storage (GCS)** — secure object storage
- **NATS JetStream** — event bus with durable consumers
- **MongoDB** — per-service persistence
- **Kubernetes** — service orchestration
- **Skaffold** — local development workflow

---

## Domain Entities

### Project

Represents a logical container for uploads.

Fields:
- `_user`
- `title`

---

### Batch

Represents an upload session and progress tracker.

Fields:
- `_project`
- `_user`
- `status`  
  (`CREATED`, `UPLOADING`, `FINALIZING`, `PROCESSING`, `DONE`, `FAILED`)
- `totals.expectedFiles`
- `totals.receivedFiles`
- `totals.processedFiles`
- `totals.duplicateFiles`

Design choice:
- A batch is a **state machine + counter**, not a file manifest.
- Individual documents are handled independently.

---

### Document

Represents a single uploaded file.

Fields:
- Ownership: `_project`, `_batch`, `_user`
- Identity: `originalPath`, `fileName`
- Storage:
  - `provider` (`GCS`, `S3`, `AZURE`, `LOCAL`)
  - `key`
  - `sizeBytes`
  - `contentType`
- Upload lifecycle:
  - `uploadStatus`  
    (`PENDING`, `URL_ISSUED`, `UPLOADED`, `VERIFIED`, `DISCARDED`, `FAILED`)
- Processing lifecycle:
  - `processStatus`  
    (`PENDING`, `VALIDATED`, `DUPLICATED`)

Design choice:
- Storage abstraction allows future provider changes without schema changes.

---

### Notification

Represents a persisted user notification.

Fields:
- `_user`
- `_batch`
- `type`  
  (`BATCH_UPLOADED`, `BATCH_PROCESSED`, etc.)

---

## Core Flows

### Project Creation
- Client creates a project
- Project is persisted in uploader database
- Optional event emission for downstream systems

---

### Batch Creation
- Client creates a batch with `expectedFiles`
- Establishes a strict upper bound on upload volume
- Enables accurate progress tracking

---

### Document Upload (Signed URL Flow)

1. Client requests document creation
2. Uploader validates batch ownership and limits
3. Document is persisted with `URL_ISSUED`
4. Signed GCS upload URL is returned
5. Client uploads directly to GCS

Benefits:
- Upload traffic bypasses backend servers
- Scales with GCS instead of Node processes

---

### Upload Confirmation
- Client confirms document upload
- Uploader verifies file existence and metadata in GCS
- Document status updated to `UPLOADED` / `VERIFIED`
- Batch transitions to `FINALIZING` when complete
- Events are emitted

---

### Asynchronous Processing (Scheduler)

- Cron job scans batches in `FINALIZING`
- Documents are grouped per batch
- File hash retrieved from GCS metadata (`crc32c` / `md5`)
- In-memory set used to detect duplicates
- Document status updated accordingly
- Batch counters updated
- Batch marked `DONE` when complete
- Events emitted

---

## Event-Driven Architecture

### Event Bus
- **NATS JetStream** used for durable, replayable messaging
- Enables loose coupling between services
- Supports at-least-once delivery semantics

### Event Naming Convention
Examples:
- `batch_uploader:created`
- `document_uploader:updated`
- `batch_scheduler:updated`
- `batch_uploader:notified`

This convention:
- Encodes ownership
- Improves observability
- Simplifies routing and debugging

---

## Security Model

### Storage Security
- Buckets are private
- Uploads are performed via time-limited signed URLs
- Each URL is scoped to a single object

### Access Control
- Ownership enforced at API level (`_user`, `_project`, `_batch`)
- Authentication layer can be added without changing domain logic

### Encryption
- GCS provides encryption at rest by default

---

## Scalability Strategy

### Upload Scalability
- Direct-to-GCS uploads remove backend bottlenecks
- Uploader service remains lightweight and horizontally scalable

### Processing Scalability
Current:
- Controlled cron-based batching

---

## Infrastructure and Deployment

- Kubernetes Deployments per service
- MongoDB deployed locally per service
- NATS with JetStream enabled
- Ingress routing per backend
- Secrets injected via Kubernetes Secrets

---

This document reflects the **actual implementation** present in the monorepo and its submodules.
