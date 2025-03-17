The PROCEED Management System has a _Scheduler_ to trigger actions repeatedly after a defined timeout. For example, to delete all created Guest Accounts after a while of non-activity.

Since we target two deployment environments - cloud and self-hosted - we use different Scheduler implementations. In the cloud, we use the pre-existing scheduler of the cloud provider. For the self-hosted deployment, we use our own scheduler based on [the `cron` lib](https://www.npmjs.com/package/cron).


## Configuring the Schedulers

Until now, it is sufficient to run the Scheduler only once a day **(default: 3am)** and this triggers all jobs. Later, we may implement to run different jobs at different time intervals.

The scheduler is configured differently for the cloud and the self-hosted deployment. In the cloud, we use the UI interfaces of the cloud provider to set the scheduler interval. For the self-hosted deployment, we use the Management System Administration page for configuration.

![image](https://github.com/user-attachments/assets/ad5e2f3c-b819-4e27-ad61-6b222b452f25)

![image](https://github.com/user-attachments/assets/697f663e-12cc-4ab2-afb2-85a09f9f9d55)


   


## 
  - [ ] create scheduler job for deleting unused Guest Accounts, default value of 30 days not logged in
  - [ ] create scheduler job for deleting old Aartefacts with ref counter == 0, default value of 7 days after counter gets 0


modularitätsproblem: http endpunkte
