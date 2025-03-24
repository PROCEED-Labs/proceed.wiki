The Management System (MS) can be configured in multiple ways:
- **Environment Variables:** 
- **Pre-Defined System Settings:** 
- **Pre-Defined Personal Space Settings:**
- **Pre-Defined Organizational Space Settings:**


For some use cases, we also create specificially compiled versions of the MS. 

- Env-Variables read at Startup, not stored into the DB
- the other Settings are stored in the DB (could also be set-up with an initial script within the seeding file)


```
// in Backend, e.g. server components
import { env } from '@/lib/env-vars';
... env.YYY ...


// in Frontend, e.g. client components
const Component = () => {
  const env = use(EnvVarsContext);

  ... env.PROCEED_PUBLIC_YYY ...
}
```

## Environment Variables

See File

| Config Key | Default Value | Type and Values | Explanation|
| --- | --- | --- | --- |
| PROCEED_PUBLIC_PROCESS_DOCUMENTATION | "TRUE" | Boolean: "TRUE" or "FALSE" |  |
| PROCEED_PUBLIC_PROCESS_AUTOMATION | "FALSE" | Boolean: "TRUE" or "FALSE" |  |
| PROCEED_PUBLIC_CONFIG_SERVER | "FALSE" | Boolean: "TRUE" or "FALSE" |  |
| --- |
| PROCEED_PUBLIC_MAILSERVER_ACTIVE | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the possibility for using a mail server in PROCEED (if the connection settings are correct). |
| MAILSERVER_URL | "" | String | The URL of the SMTP server to send mails. |
| MAILSERVER_PORT | "465" | Number | The PORT of the SMTP server to send mails. We use SMTP with encryption to connect to the mail server. |
| MAILSERVER_MAILADDRESS_GENERAL | "" | String | The mail address for the general, administrative, user-independent mails of the MS. E.g. "no-reply@proceed-labs.org" for registration mails. |
| MAILSERVER_MAILPASSWORD_GENERAL | "" | String | The password for the general mail address of the MS.|
| --- |
| PROCEED_PUBLIC_IAM_ACTIVE | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the identity and access management, so that 1. users can register and login, 2. organizations with multiple users and roles/rights can be created. If deactivated (false), resources like processes are created under the default user "Admin". |
| PROCEED_PUBLIC_IAM_LOGIN_MAIL_ACTIVE | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates that users can login and register via mail. (Mail server settings must be set.) |
| PROCEED_PUBLIC_ IAM_LOGIN_USER_PASSWORD_ACTIVE | "TRUE" | Boolean: "TRUE" or "FALSE | Activates that users can login and register via username and password. |
| PROCEED_PUBLIC_ IAM_PERSONAL_SPACES_ACTIVE | "TRUE" | Boolean: "TRUE" or "FALSE | Activates that users have their own personal space. (Besides being in multiple organizational spaces.) |
| PROCEED_PUBLIC_ IAM_ONLY_ONE_ORGANIZATIONAL_SPACE | "FALSE" | Boolean: "TRUE" or "FALSE" | Only one Organizational Space is allowed in PROCEED MS. (Also no Personal Spaces.) This is useful for local deployment in a company. The organization information is defined in a seed file. It is not possible to switch to another Space. |
| --- |
| SCHEDULER_TOKEN |  | String | A unique, secret token that the scheduler uses for triggering the tasks from outside. Main reason: for the cloud deployment, the scheduler is external and needs to trigger the tasks from outside.  |
| SCHEDULER_INTERVAL | "0 3 * * *" | String with cron values | Sets the time when the [Scheduler](PROCEED-MS-Scheduler) must run. Default: every day at 3am. |
| SCHEDULER_JOB_DELETE_INACTIVE_GUESTS | 30 | Days as Integer | The timeout for deleting inactive guest accounts. |
| SCHEDULER_JOB_DELETE_OLD_ARTIFACTS | 7 | Days as Integer | The timeout for deleting artifacts with a ref counter of 0.  |


MS_ENABLED_RESOURCES=['Process', 'Folder', 'GanttChart']

- MQTT Server

## System Settings


PROCEED_PUBLIC_PROCESS_DOCUMENTATION -> Unter-Einstellungen: 'Process', 'Folder', 'GanttChart'
- weitere einstellungen

- wie werden Funktionlitäten/Resourcen aktiivert oder deaktiviert?
- wie handhaben wir unter-einstellungen
- sollten wir wirklich zw. env- und system-variablen unterscheiden? wieso? -> oder gleich?

 Resourcen src/management-system-v2/lib/ability/caslAbility.ts



