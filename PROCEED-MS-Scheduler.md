The PROCEED Management System has a _Scheduler_ to trigger actions repeatedly after a defined timeout. For example, to delete all created Guest Accounts after a while of non-activity.

Since we target two deployment environments - cloud and self-hosted - we use different Scheduler implementations. In the cloud, we use the pre-existing scheduler of the cloud provider. For the self-hosted deployment, we use our own scheduler based on [the `cron` lib](https://www.npmjs.com/package/cron).

By default, the Scheduler runs once a day at 3am.

## 
  - [ ] create scheduler job for deleting unused Guest Accounts, default value of 30 days not logged in
  - [ ] create scheduler job for deleting old Aartefacts with ref counter == 0, default value of 7 days after counter gets 0


modularitätsproblem: http endpunkte
