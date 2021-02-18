# Slack Orb For CircleCI

Easily send customized Slack notifications as a part of your CI/CD pipeline, using rich templates.

[What are Orbs?](https://circleci.com/orbs/)

## Usage

The Slack orb makes use of OAuth to post messages to your Slack workspace. Follow our [setup guide](./Setup) for authenticating with Slack.

For full usage guidelines, see the [orb registry listing](http://circleci.com/orbs/registry/orb/circleci/slack).

## Templates

The Slack Orb comes with a number of included templates to get your started with minimal setup. Feel free to use an included template or create your own.

| Template Preview  | Template  | Description |
| ------------- | ------------- | ------------- |
| ![basic_success_1](./img/templates/basic_success_1.png)  | basic_success_1   | Should be used with the "pass" event. |
| ![basic fail](./img/templates/basic_fail_1.png)| basic_fail_1   | Should be used with the "fail" event. |
| ![successful tagged deploy](./img/templates/success_tagged_deploy_1.png) | success_tagged_deploy_1   | To be used in the event of a successful deployment job. _see orb usage examples_ |
| ![basic on hold](./img/templates/basic_on_hold_1.png)  | basic_on_hold_1   | To be used in the on-hold job. _see orb usage examples_  |


## Custom Message Template

  1. Open the Slack Block Kit Builder: https://app.slack.com/block-kit-builder/
  2. Design your desired notification message.
  3. Replace any placeholder values with $ENV environment variable strings.
  4. Set the resulting code as the value for your `custom` parameter.

  ```yaml
- slack/notify:
      event: always
      custom: |
        {
          "blocks": [
            {
              "type": "section",
              "fields": [
                {
                  "type": "plain_text",
                  "text": "*This is a text notification*",
                  "emoji": true
                }
              ]
            }
          ]
        }
  ```


## Branch Filtering

Limit Slack notifications to particular branches with the "branch_pattern" parameter.


> A comma separated list of regex matchable branch names. Notifications will only be sent if sent from a job from these branches. By default ".+" will be used to match all branches. Pattern must match the full string, no partial matches.

See usage examples.


## FAQ
View the [FAQ Page](./FAQ)