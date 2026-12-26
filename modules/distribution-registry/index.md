---
title: Distribution Registry
categories:
  - other
docs:
  - id: go
    url: https://golang.testcontainers.org/modules/registry/
    maintainer: core
    example: |
      ```go
      registryContainer, err := registry.RunContainer(context.Background(), testcontainers.WithImage("registry:2.8.3"))
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/registry
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/cncf_distribution/struct.CncfDistribution.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::cncf_distribution::CncfDistribution::default().start()
      ```
    installation: |
      ```bash
      cargo add -F cncf_distribution --dev testcontainers-modules
      ```
description: |
  The Open Source Registry implementation for storing and distributing container images and other content using the OCI Distribution Specification.
---
