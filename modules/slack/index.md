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
      // Import mock "github.com/mdelapenya/testcontainers-go-slack" alongside "github.com/slack-go/slack".
      // Build slack-mock:local first with ./build-image.sh in the module repository.
      ctx := t.Context()
      workspace, err := mock.Run(ctx, "slack-mock:local")
      testcontainers.CleanupContainer(t, workspace)
      require.NoError(t, err)

      api, err := workspace.APIURL(ctx)
      require.NoError(t, err)
      bot := slack.New(mock.BotToken, slack.OptionAPIURL(api))
      _, _, err = bot.PostMessageContext(ctx, "C0GENERAL0", slack.MsgOptionText("hello", false))
      require.NoError(t, err)
      ```
    installation: |
      ```bash
      go get github.com/mdelapenya/testcontainers-go-slack
      ```
description: |
  Test Slack bots against a disposable workspace powered by [slack-mock](https://github.com/desplega-ai/slack-mock).
  Send messages through the Slack Web API, receive events over Socket Mode, and inspect conversations in a browser
  without a Slack account or app registration.
---
