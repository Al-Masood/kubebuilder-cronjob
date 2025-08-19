# Kubebuilder CronJob Controller Tutorial

This tutorial shows how to build a **CronJob controller** using Kubebuilder.
Reference: [Kubebuilder Book – CronJob Tutorial](https://book.kubebuilder.io/cronjob-tutorial/cronjob-tutorial)

---

## 1. Tutorial: Building CronJob

```bash
mkdir project
cd project
kubebuilder init --domain tutorial.kubebuilder.io --repo tutorial.kubebuilder.io/project
```

---

## 1.4 Adding a new API

```bash
kubebuilder create api --group batch --version v1 --kind CronJob
```

---

## 1.5 Designing an API

Edit the API type definitions in:

```
project/api/v1/cronjob_types.go
```

---

## 1.7 Implementing a controller

Write the reconciliation logic in:

```
project/internal/controller/cronjob_controller.go
```

---

### 1.7.1 You said something about main?

Update the manager setup in:

```
project/cmd/main.go
```

---

## 1.8 Implementing defaulting/validating webhooks

```bash
kubebuilder create webhook --group batch --version v1 --kind CronJob --defaulting --programmatic-validation
```

Edit the webhook logic in:

```
project/internal/webhook/v1/cronjob_webhook.go
```

---

## 1.9 Running and deploying the controller

```bash
make manifests
```
```bash
make install
```
```bash
export ENABLE_WEBHOOKS=false
make run
```

Create a sample resource at:

```
config/samples/batch_v1_cronjob.yaml
```

Apply and test:

```bash
kubectl create -f config/samples/batch_v1_cronjob.yaml
kubectl get cronjobs
kubectl get jobs
```

---

```bash
make docker-build docker-push IMG=<some-registry>/<project-name>:tag
make deploy IMG=<some-registry>/<project-name>:tag
```

---

### 1.9.1 Deploying cert-manager

```bash
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.18.2/cert-manager.yaml
```

---

### 1.9.2 Deploying Admission Webhooks

```bash
make docker-build docker-push IMG=<some-registry>/<project-name>:tag
kind load docker-image <your-image-name>:tag --name <your-kind-cluster-name>
```

Enable the webhook and cert-manager configuration through kustomize in:

```
config/default/kustomization.yaml
```

```bash
make deploy IMG=<some-registry>/<project-name>:tag
kubectl create -f config/samples/batch_v1_cronjob.yaml
```

```bash
make run
```

---

## 1.10 Writing Controller Tests

Write test files:

```
project/internal/controller/suite_test.go
project/internal/controller/cronjob_controller_test.go
```

Setup the environment and run tests:

```bash
make setup-envtest
go test ./internal/controller/ -v
```
