---
title: VictoriaStack
categories:
  - other
docs:
  - id: go
    url: https://golang.testcontainers.org/modules/victoriastack/
    maintainer: core
    example: |
      ```go
      vmContainer, err := vmsingle.Run(context.Background(), "victoriametrics/victoria-metrics:v1.158.0")
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/victoriastack
      ```
description: |
  VictoriaStack provides VictoriaMetrics for metrics, VictoriaLogs for logs,
  and VictoriaTraces for traces. The Go module lets integration tests run each
  backend as a single node or a cluster.
---
