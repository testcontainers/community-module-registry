---
title: Vault
categories:
  - other
docs:
  - id: java
    url: https://java.testcontainers.org/modules/vault/
    maintainer: core
    example: |
      ```java
      var vault = new VaultContainer<>(DockerImageName.parse("hashicorp/vault:1.13.0"));
      vault.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>org.testcontainers</groupId>
          <artifactId>testcontainers-vault</artifactId>
          <version>2.0.1</version>
          <scope>test</scope>
      </dependency>
      ```
  - id: go
    url: https://golang.testcontainers.org/modules/vault/
    maintainer: core
    example: |
      ```go
      vaultContainer, err := vault.Run(context.Background(),
        "hashicorp/vault:1.13.0",
        vault.WithToken("root-token"),
        vault.WithInitCommand("secrets enable transit", "write -f transit/keys/my-key"),
        vault.WithInitCommand("kv put secret/test1 foo1=bar1"),
      )
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/vault
      ```
  - id: nodejs
    url: https://node.testcontainers.org/modules/vault/
    maintainer: core
    example: |
      ```javascript
      const container = await new VaultContainer("hashicorp/vault:1.20.1").withVaultToken(VAULT_TOKEN).start();
      ```
    installation: |
      ```bash
      npm install @testcontainers/vault --save-dev
      ```
  - id: python
    url: https://testcontainers-python.readthedocs.io/en/latest/modules/vault/README.html
    maintainer: core
    example: |
      ```python
      with VaultContainer("hashicorp/vault:1.16.1") as vault_container:
          connection_url = vault_container.get_connection_url()
          client = hvac.Client(url=connection_url, token=vault_container.root_token)
      ```
    installation: |
      ```bash
      pip install testcontainers[vault]
      ```
  - id: dotnet
    url: https://www.nuget.org/packages/Testcontainers.Vault
    maintainer: core
    example: |
      ```csharp
      var vaultContainer = new VaultBuilder("hashicorp/vault:2.2")
        .WithInitCommand("secrets enable transit", "kv put secret/app user=demo")
        .Build();
      await vaultContainer.StartAsync();
      ```
    installation: |
      ```bash
      dotnet add package Testcontainers.Vault
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/hashicorp_vault/struct.HashicorpVault.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::hashicorp_vault::HashicorpVault::default().start()
      ```
    installation: |
      ```bash
      cargo add -F hashicorp_vault --dev testcontainers-modules
      ```
description: |
  HashiCorp Vault is an identity-based secrets and encryption management system for storing API encryption keys, passwords, and certificates.
---
