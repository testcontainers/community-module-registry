---
title: Odoo
categories:
  - other
docs:
  - id: nodejs
    url: https://github.com/godoo-dev/godoo-ts/tree/main/packages/testcontainers
    maintainer: community
    example: |
      ```typescript
      import { startOdoo } from "@godoo-dev/testcontainers";

      const odoo = await startOdoo({
        modules: ["sale"],
        database: "test_db",
        adminPassword: "admin",
      });
      const records = await odoo.client.searchRead("res.partner", []);
      await odoo.cleanup();
      ```
    installation: |
      ```bash
      npm install -D @godoo-dev/testcontainers
      ```
  - id: python
    url: https://github.com/godoo-dev/godoo-py/tree/main/packages/godoo-testcontainers
    maintainer: community
    example: |
      ```python
      from godoo.testcontainers import OdooTestContainer

      container = OdooTestContainer(modules=["sale"], properties={})
      started = await container.start()
      # started.client is an authenticated OdooClient
      await started.cleanup()
      ```
    installation: |
      ```bash
      pip install godoo-testcontainers
      ```
description: |
  Odoo is an open-source ERP and business applications suite.
  These community modules provision disposable Odoo 18 and 19 containers with PostgreSQL,
  module installation, and database snapshots for integration testing.
---
