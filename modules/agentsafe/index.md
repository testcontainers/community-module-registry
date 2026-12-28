---
title: AgentSafe
categories:
  - authorization
docs:
  - id: java
    url: https://github.com/decionis/agentsafe/tree/master/java/testcontainers
    maintainer: official
    example: |
      ```java
      var agentsafe = new AgentSafeContainer()
          .withPolicyPreset("payments")
          .withUpstream("http://host.testcontainers.internal:8081")
          .withMode(AgentSafeContainer.Mode.ENFORCEMENT);
      agentsafe.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>com.decionis</groupId>
          <artifactId>agentsafe-testcontainers</artifactId>
          <version>0.1.0</version>
          <scope>test</scope>
      </dependency>
      ```
description: |
  AgentSafe is the open-source runtime for Decionis Control. It sits in front of an AI agent's writes, decides each one on your own signed policy before it reaches your service, holds exceptions for a person, and keeps a chained record of every decision that verifies offline. The module runs the gateway for a test with no Decionis account: it sends nothing to Decionis, and the only requests it makes are the ones it forwards to the upstream you name.
---
