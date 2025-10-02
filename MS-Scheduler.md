The PROCEED Management System has a _Scheduler_ to trigger actions (we call them "Scheduling Tasks") repeatedly. For example, to delete all created Guest Accounts after a while of non-activity.

Since we target two deployment environments - cloud and self-hosted - we use different Scheduler implementations. In the cloud, we use the pre-existing scheduler of the cloud provider which triggers the Scheduling Tasks via a REST call. For the self-hosted deployment, we use our own scheduler based on [the `cron` lib](https://www.npmjs.com/package/cron) which calls the Scheduling Tasks internally.

<img width="1352" height="739" alt="image" src="https://github.com/user-attachments/assets/942a3453-0b78-4b46-99fb-ebb1a6c35ebd" />



## Configuring the Schedulers

(Also see the [env var configuration wiki page](https://github.com/PROCEED-Labs/proceed/wiki/MS-Configuration#configurable-values-of-environment-variables-and-system-settings) for more details about the configuration.)

Until now, it is sufficient that the Scheduler runs only once a day **(default: 3am)** which triggers all Scheduling Tasks inside the MS.
The scheduler is configured differently for the cloud and the self-hosted deployment.  

For the self-hosted deployment, we use the Management Systems environment variable `SCHEDULER_INTERNAL_ACTIVE = true` to active the internal Scheduler, which runs at the configured time set with the env variable `SCHEDULER_INTERNAL_INTERVAL` (default: `"0 3 * * *"`).

In the cloud, the Management Systems environment variable `SCHEDULER_INTERNAL_ACTIVE` must be set to `false`. A security token should be set in the env var `SCHEDULER_SECURITY_TOKEN`, so that the cloud scheduler can call `HTTP POST /scheduler/tasks/all` with the header field `X-PROCEED-SCHEDULER-SECURITY-TOKEN: <token>`.
Then, we use the UI interfaces of the cloud provider to set the scheduler interval.

![image](https://github.com/user-attachments/assets/ad5e2f3c-b819-4e27-ad61-6b222b452f25)

![image](https://github.com/user-attachments/assets/697f663e-12cc-4ab2-afb2-85a09f9f9d55)


## Scheduling Tasks

See the [env var configuration wiki page](https://github.com/PROCEED-Labs/proceed/wiki/MS-Configuration#configurable-values-of-environment-variables-and-system-settings), since every task has an environment variable which sets the default _time_.
