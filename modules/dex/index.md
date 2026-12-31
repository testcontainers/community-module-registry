---
title: Dex
categories:
  - authentication
docs:
  - id: java
    url: https://github.com/Kehrlann/testcontainers-dex
    maintainer: community
    example: |
      ```java
      var container = new DexContainer(DexContainer.DEFAULT_IMAGE_NAME.withTag(DexContainer.DEFAULT_TAG))
            .withClient(new DexContainer.Client("client-1", "client-1-secret", "https://one.example.com/authorized"))
            .withUser(new DexContainer.User("alice", "alice@example.com", "alice-password"));
      container.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>wf.garnier</groupId>
          <artifactId>testcontainers-dex</artifactId>
          <version>3.2.0</version>
          <scope>test</scope>
      </dependency>
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/dex/struct.Dex.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::dex::Dex::default().start()
      ```
    installation: |
      ```bash
      cargo add -F dex --dev testcontainers-modules
      ```
description: |
  Dex is an identity service that uses OpenID Connect to drive authentication for other apps.

  Read more:
  - [Official website](https://dexidp.io)
  - [Documentation](https://dexidp.io/docs/)
  - [Github project](https://github.com/dexidp/dex)
---
