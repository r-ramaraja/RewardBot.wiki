# Create a Slack App
* Create a new Slack workspace. Check [here](https://slack.com/help/articles/206845317-Create-a-Slack-workspace) for more details.
* Create a new Slack app in this workspace. You can create the app from [here](https://api.slack.com/apps/new).
* After you fill out an app name and pick a workspace to install it to, hit the `Create App` button.

# Configuring the Slack App

## OAuth & Permissions
* Navigate to the `OAuth & Permissions` on the left sidebar and scroll down to the Bot Token Scopes section. Click `Add an OAuth Scope`.
* Add the following scopes:
    * [channels:history](https://api.slack.com/scopes/channels:history)
    * [chat:write](https://api.slack.com/scopes/chat:write)
    * [commands](https://api.slack.com/scopes/commands)
    * [groups:history](https://api.slack.com/scopes/groups:history)
    * [im:history](https://api.slack.com/scopes/im:history)
    * [im:read](https://api.slack.com/scopes/im:read)
    * [im:write](https://api.slack.com/scopes/im:write)
    * [incoming-webhook](https://api.slack.com/scopes/incoming-webhook)
    * [incoming-webhook](https://api.slack.com/scopes/incoming-webhook)
    * [mpim:history](https://api.slack.com/scopes/mpim:history)
    * [mpim:read](https://api.slack.com/scopes/mpim:read)
    * [mpim:write](https://api.slack.com/scopes/mpim:write)
    * [users:read](https://api.slack.com/scopes/users:read)

* Scroll up to the top of the `OAuth & Permissions` page and click `Install App to Workspace`. You’ll be led through Slack’s OAuth UI, where you should allow your app to be installed in your development workspace.

## Event Subscriptions
* Click `Event Subscriptions` on the left sidebar. Turn on the switch labeled `Enable Events`.
* Add your Ngrok request URL endpoint to the `Request URL` text field. Eg. https://da1d-208-97-199-10.ngrok-free.app/slack/events
* Under `Subscribe to Bot Events`, click on `Add Bot User Event`, and add the following:
    * [message.channels](https://api.slack.com/events/message.channels)
    * [message.groups](https://api.slack.com/events/message.groups)
    * [message.im](https://api.slack.com/events/message.im)
    * [message.mpim](https://api.slack.com/events/message.mpim)
* After you’ve selected the events you want your bot to listen to, click the green `Save Changes` button.

## Interactivity & Shortcuts
* Click `Interactivity & Shortcuts` on the left sidebar. Turn on the switch labeled `Interactivity`.
* Add your Ngrok request URL endpoint to the `Request URL` text field. Eg. https://da1d-208-97-199-10.ngrok-free.app/slack/interactive-endpoint
* Click the green `Save Changes` button.

## Incoming Webhooks
* Click `Incoming Webhooks` on the left sidebar. 
* If not present already, then click on `Add New Webhook to Workspace`. Choose a channel and click `Allow`.
The channel should be a dedicated public channel used exclusively for the bot to post messages.

## Slash Commands
* Click `Slash Commands` on the left sidebar.
* Click on `Create New Command`.
* For the award points command, do the following,
    * Give the command name as `/reward`
    * Add the request URL. Eg. https://da1d-208-97-199-10.ngrok-free.app/slack/command
    * [Optional] Give a description and hint.
* For the leaderboard command, do the following,
    * Give the command name as `/leaderboard`
    * Add the request URL. Eg. https://da1d-208-97-199-10.ngrok-free.app/slack/command
    * [Optional] Give a description and hint.

## App Home
* Click `App Home` on the left sidebar.
* Scroll down and turn on the switch labeled `Messages Tab`.
* Check the box that says `Allow users to send Slash commands and messages from the messages tab`.
* [Optional] Turn off the switch labeled `Home Tab`.

## App Manifest
* Click `App Manifest` on the left sidebar.
* Confirm if `messages_tab_read_only_enabled` is set to `false`.

# Configuring the project
* Copy your `Signing Secret` from the `Basic Information` page and then paste it into the project's [.env](https://github.com/r-ramaraja/RewardBot/blob/main/.env) file.
* Copy your bot (xoxb) token from the `OAuth & Permissions` page and then paste it into the project's [.env](https://github.com/r-ramaraja/RewardBot/blob/main/.env) file.
* Copy the webhook URL from the `Incoming Webhooks` page and then paste it into the project's [.env](https://github.com/r-ramaraja/RewardBot/blob/main/.env) file.

