---
title: OliviaDB
categories:
  - nosql-database
docs:
  - id: java
    url: https://docs.olivia-db.com/latest/testing/
    maintainer: community
    example: |
      ```java
      @Container
      static OliviaDbContainer db = new OliviaDbContainer("ghcr.io/oliviadb/oliviadb:0.7.0")
              .withSchema(Path.of("src/main/resources/ledger.olv"))
              .withKey("teller", Map.of());
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>com.olivia-db</groupId>
          <artifactId>oliviadb-testcontainers</artifactId>
          <version>0.7.0</version>
          <scope>test</scope>
      </dependency>
      ```
description: |
  OliviaDB is an Apache-2.0 next-generation database for the agentic enterprise: business applications and AI agents on the same transactional data, with a record and its children read in one call and access rules per agent. The module starts the server image, generates a certificate and keys, and hands the test a client.
---
