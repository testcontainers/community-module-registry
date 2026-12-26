---
title: CrateDB
categories:
  - relational-database
docs:
  - id: go
    url: https://golang.testcontainers.org/modules/cratedb/
    maintainer: core
    example: |
      ```go
      cratedbContainer, err := cratedb.Run(context.Background(), "crate:5.7")
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/cratedb
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/cratedb/struct.CrateDB.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::cratedb::CrateDB::default().start()
      ```
    installation: |
      ```bash
      cargo add -F cratedb --dev testcontainers-modules
      ```
description: |
  CrateDB is a distributed and scalable SQL database for storing and analyzing massive amounts of data in near real-time.
---
