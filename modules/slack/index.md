---
title: Slack
categories:
  - other
docs:
  - id: go
    url: https://github.com/mdelapenya/testcontainers-go-slack
    maintainer: community
    example: |
      ```go
      slackContainer, err := slack.Run(context.Background(), "slack-mock:local")
      ```
    installation: |
      ```bash
      go get github.com/mdelapenya/testcontainers-go-slack
      ```
description: |
  Test Slack bots against a disposable workspace powered by [slack-mock](https://github.com/desplega-ai/slack-mock).
  Send messages through the Slack Web API, receive events over Socket Mode, and inspect conversations in a browser
  without a Slack account or app registration.
  Build `slack-mock:local` with [the module’s build script](https://github.com/mdelapenya/testcontainers-go-slack#try-it).
---
