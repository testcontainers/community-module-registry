---
title: Emulator
categories:
  - cloud
docs:
  - id: java
    url: https://github.com/Seelan-Tech/testcontainers-emulator
    maintainer: community
    example: |
      ```java
      var emulator = new EmulatorContainer();
      emulator.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>com.seelantech</groupId>
          <artifactId>testcontainers-emulator</artifactId>
          <version>0.1.0</version>
          <scope>test</scope>
      </dependency>
      ```
description: |
  Runs the AWS Emulator in a throwaway container for integration tests. The emulator image is built on first use from the emulator's own package, with a random port and no state shared with a local install. Optionally shows the test emulator in [Emulator Console](https://github.com/Seelan-Tech/emulator-console) while the test runs. Not affiliated with AWS.
---
