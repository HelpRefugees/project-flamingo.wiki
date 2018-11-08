Project Flamingo is relatively straightforward to deploy to
[Cloud Foundry](https://www.cloudfoundry.org/), this is performed automatically
by the Travis build (normal commits are deployed to an acceptance space, tagged
commits are deployed to a production space).

However, there are a few things you need to set up when deploying to a new
space:

- Create a MongoDB service in the space your app will be deployed and name it
  `flamongo-db` (we're using
  [mLab](https://console.run.pivotal.io/marketplace/services/c72eba27-c3f6-4ccb-b2fb-0a74e8ce0a25)
  on [Pivotal Web Services](https://run.pivotal.io/)). Alter

- Set the `SESSION_SECRET` environment variable, which is used as the
  [`secret`](https://www.npmjs.com/package/express-session#secret) parameter for
  `express-session`. You should make this a random string, e.g. using:

  ```bash
  python -c "import random; print format(random.randrange(16**30), '030x')"
  ```

- Set the `EMAIL_WEBHOOK` environment variable, which is used by
  `scripts/email-sender.js` to dispatch emails for e.g. due report reminders and
  password resets. This webhook should expect a POST request with a JSON payload
  containing: `recipients`, an array of recipient email addresses; `task`, the
  specific task the email relates to (e.g. `"reset-password"` for the password
  reset email); and other task-specific arbitrary keys (e.g. the password reset
  will also include a `"resetToken"`). We're using [Zapier](https://zapier.com)
  to manage this; you can see the email templates used in production in
  `scripts/templates` (in the acceptance environment we just send the raw
  payload to a Slack channel for testing).

- Organise for the `generate-reports` script to be run at least monthly, to
  generate the new reporting period's reports (we're using
  [Scheduler for PCF](https://console.run.pivotal.io/marketplace/services/0b24bc9b-c267-4607-9d80-6f4c9f32ccdf)
  to run the [task](https://docs.cloudfoundry.org/devguide/using-tasks.html)
  `yarn generate-reports` at 5am on the 1st of every month with the
  [cron pattern](https://docs.pivotal.io/pcf-scheduler/1-2/using-jobs.html#schedule-job)
  `0 5 1 * ?`).

- Organise for the `send-due-emails` script to be run on the third of each
  month, to remind implementing partners to submit their reports (we're using
  [Scheduler for PCF](https://console.run.pivotal.io/marketplace/services/0b24bc9b-c267-4607-9d80-6f4c9f32ccdf)
  to run the [task](https://docs.cloudfoundry.org/devguide/using-tasks.html)
  `yarn send-due-emails` at 5am on the 3rd of every month with the
  [cron pattern](https://docs.pivotal.io/pcf-scheduler/1-2/using-jobs.html#schedule-job)
  `0 5 3 * ?`).

### Production Release

The easiest way to cut a release is to use
[`yarn version`](https://yarnpkg.com/lang/en/docs/cli/version/), which will
update the version in the `package.json` and create and tag an appropriate
commit.

### Administration Panel

While we don't have much in the way of administrative features in the app
itself, you can install an admin panel in Cloud Foundry to make updating the
database more straightforward. We've created
[a fork of `mongo-express`](https://github.com/HelpRefugees/mongo-express) with
an updated manifest file and added a deploy script that you can use as follows:

```bash
./deploy.sh <admin-username> <admin-password>
```

You need to install the [CF CLI](https://github.com/cloudfoundry/cli) for this
script to work, and to log in to the appropriate Cloud Foundry foundation and
target the correct org and space for your app.

The deploy script will pick a random route for the admin panel, to avoid
conflicts with other, similarly-named apps.
