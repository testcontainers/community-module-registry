---
title: Elasticsearch
categories:
  - nosql-database
  - vector-database
docs:
  - id: java
    url: https://java.testcontainers.org/modules/elasticsearch/
    maintainer: core
    example: |
      ```java
      var elastic = new ElasticsearchContainer(DockerImageName.parse("docker.elastic.co/elasticsearch/elasticsearch:7.9.2"));
      elastic.start();
      ```
    installation: |
      ```xml
      <dependency>
          <groupId>org.testcontainers</groupId>
          <artifactId>testcontainers-elasticsearch</artifactId>
          <version>2.0.1</version>
          <scope>test</scope>
      </dependency>
      ```
  - id: go
    url: https://golang.testcontainers.org/modules/elasticsearch/
    maintainer: core
    example: |
      ```go
      elasticsearchContainer, err := elasticsearch.Run(context.Background(), "docker.elastic.co/elasticsearch/elasticsearch:8.9.0")
      ```
    installation: |
      ```bash
      go get github.com/testcontainers/testcontainers-go/modules/elasticsearch
      ```
  - id: dotnet
    url: https://www.nuget.org/packages/Testcontainers.Elasticsearch
    maintainer: core
    example: |
      ```csharp
      var elasticsearchContainer = new ElasticsearchBuilder("elasticsearch:8.6.1")
        .Build();
      await elasticsearchContainer.StartAsync();
      ```
    installation: |
      ```bash
      dotnet add package Testcontainers.Elasticsearch
      ```
  - id: nodejs
    url: https://node.testcontainers.org/modules/elasticsearch/
    maintainer: core
    example: |
      ```javascript
      const container = await new ElasticsearchContainer("elasticsearch:7.17.7").start();
      ```
    installation: |
      ```bash
      npm install @testcontainers/elasticsearch --save-dev
      ```
  - id: python
    url: https://testcontainers-python.readthedocs.io/en/testcontainers-v4.15.0/community/elasticsearch.html
    maintainer: core
    example: |
      ```python
      import urllib.request

      from testcontainers.community.elasticsearch import ElasticSearchContainer

      with ElasticSearchContainer("elasticsearch:8.12.2", mem_limit="3G") as es:
          host = es.get_container_host_ip()
          port = es.get_exposed_port(es.port)
          with urllib.request.urlopen(f"http://{host}:{port}") as response:
              print(response.read().decode())
      ```
    installation: |
      This example requires Python 3.10 or later.

      ```bash
      pip install "testcontainers[elasticsearch]>=4.15.0"
      ```
  - id: rust
    url: https://docs.rs/testcontainers-modules/latest/testcontainers_modules/elastic_search/struct.ElasticSearch.html
    maintainer: community
    example: |
      ```rust
      testcontainers_modules::elastic_search::ElasticSearch::default().start()
      ```
    installation: |
      ```bash
      cargo add -F elastic_search --dev testcontainers-modules
      ```
description: |
  Elasticsearch is a search and analytics engine based on Apache Lucene. It provides a distributed, multitenant-capable full-text search engine with an HTTP web interface and schema-free JSON documents.
---
