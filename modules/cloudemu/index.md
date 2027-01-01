---
title: CloudEmu
categories:
  - cloud
docs:
  - id: go
    url: https://github.com/stackshy/cloudemu/tree/development/contrib/testcontainers
    maintainer: official
    example: |
      ```go
      cloudemuContainer, err := cloudemu.Run(context.Background())
      ```
    installation: |
      ```bash
      go get github.com/stackshy/cloudemu/contrib/testcontainers
      ```
description: |
  CloudEmu is a free, open-source local emulator for AWS, Azure, Google Cloud, OCI and Kubernetes in one container.
  This module starts it for your Go tests and gives them an endpoint each for AWS, Azure and Google Cloud.
---
