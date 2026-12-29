---
title: Dynoxide
categories:
  - nosql-database
docs:
  - id: java
    url: https://github.com/nubo-db/dynoxide-testcontainers
    maintainer: official
    example: |
      ```java
      var dynoxide = new DynoxideContainer();
      dynoxide.start();
      String endpoint = dynoxide.getEndpoint();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>dev.dynoxide</groupId>
          <artifactId>dynoxide-testcontainers</artifactId>
          <version>1.0.0</version>
          <scope>test</scope>
      </dependency>
      ```
description: |
  [Dynoxide](https://dynoxide.dev) is a DynamoDB-compatible engine written in Rust and backed by SQLite. Its container image is a download of about 5 MB and the server is ready in milliseconds, so each test class can have its own database.
---
