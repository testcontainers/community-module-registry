---
title: OpenLDAP
categories:
  - authentication
docs:
  - id: go
    url: https://golang.testcontainers.org/modules/openldap/
    maintainer: core
    example: |
      ```go
      openldapContainer, err := openldap.Run(context.Background(), "bitnami/openldap:2.6.6")
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/openldap
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/openldap/struct.OpenLDAP.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::openldap::OpenLDAP::default().start()
      ```
    installation: |
      ```bash
      cargo add -F openldap --dev testcontainers-modules
      ```
description: |
  OpenLDAP Software is an open source implementation of the Lightweight Directory Access Protocol (LDAP).
---
