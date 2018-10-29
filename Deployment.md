Project Flamingo is relatively straightforward to deploy to
[Cloud Foundry](https://www.cloudfoundry.org/), this is performed automatically
by the Travis build (normal commits are deployed to an acceptance space, tagged
commits are deployed to a production space).

However, there are a few things you need to set up when deploying to a new
space:

- Create a MongoDB service in the space your app will be deployed and name it
  `flamongo-db` (we're using
  [mLab](https://console.run.pivotal.io/marketplace/services/c72eba27-c3f6-4ccb-b2fb-0a74e8ce0a25)
  on [Pivotal Web Services](https://run.pivotal.io/)).

- **Important**: for reasons we haven't yet got to the bottom of, even though
  Cloud Foundry sets
  [the `DATABASE_URL` environment variable](https://docs.cloudfoundry.org/devguide/deploy-apps/environment-variable.html#DATABASE-URL)
  based on the bound service, the migrations fail unless you manually set that
  environment variable, copying the value from `VCAP_SERVICES`. You will have to
  do this the first time you deploy and any time the service is re-bound.

- Organise for the `generate-reports` script to be run at least monthly, to
  generate the new reporting period's reports (we're using
  [Scheduler for PCF](https://console.run.pivotal.io/marketplace/services/0b24bc9b-c267-4607-9d80-6f4c9f32ccdf)
  to run the [task](https://docs.cloudfoundry.org/devguide/using-tasks.html)
  `yarn generate-reports` at 5am on the 1st of every month with the
  [cron pattern](https://docs.pivotal.io/pcf-scheduler/1-2/using-jobs.html#schedule-job)
  `0 5 1 * ?`).