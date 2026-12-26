---
title: Oracle Free
categories:
  - relational-database
  - vector-database
docs:
  - id: java
    url: https://java.testcontainers.org/modules/databases/oraclefree/
    maintainer: core
    example: |
      ```java
      var oracle = new OracleContainer("gvenzl/oracle-free:23.4-slim-faststart");
      oracle.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>org.testcontainers</groupId>
          <artifactId>testcontainers-oracle-free</artifactId>
          <version>2.0.1</version>
          <scope>test</scope>
      </dependency>
      ```
  - id: dotnet
    url: https://www.nuget.org/packages/Testcontainers.Oracle
    maintainer: core
    example: |
      ```csharp
      var oracleContainer = new OracleBuilder("gvenzl/oracle-free:23-slim-faststart")
        .Build();
      await oracleContainer.StartAsync();
      ```
    installation: |
      ```bash
      dotnet add package Testcontainers.Oracle
      ```
  - id: nodejs
    url: https://node.testcontainers.org/modules/oraclefree/
    maintainer: core
    example: |
      ```javascript
      const container = await new OracleDbContainer("gvenzl/oracle-free:23.26.3-slim-faststart").start();
      ```
    installation: |
      ```bash
      npm install @testcontainers/oraclefree --save-dev
      ```
  - id: python
    url: https://testcontainers-python.readthedocs.io/en/latest/modules/oracle-free/README.html
    maintainer: core
    example: |
      ```python
      with OracleDbContainer() as oracle:
          engine = sqlalchemy.create_engine(oracle.get_connection_url())
      ```
    installation: |
      ```bash
      pip install testcontainers[oracle-free]
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/oracle/free/struct.Oracle.html
    maintainer: community
    example: |
      ```rust
      // On slower machines more time needed than 60 seconds may be required (see `with_startup_timeout`).
      testcontainers_modules::oracle::free::Oracle::default().start()
      ```
    installation: |
      ```bash
      cargo add -F oracle --dev testcontainers-modules
      ```
description: |
  Oracle Database Free is a free edition of the world's leading database specifically designed for anybody to develop, learn, and run on Oracle Database for free.
---
