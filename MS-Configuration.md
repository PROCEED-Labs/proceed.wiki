The Management System (MS) can be configured in multiple ways:
- **Environment Variables** and **System Settings**: are used to configure the _Management System_ by infratsructure and system administrators
- **Personal** and **Organizational Space Settings:** are used to configure Personal User and Organizational/Company Spaces

## Environment Variables and System Settings

_Environment Variables_ are given to the MS at startup. So, they are read in only once at startup and their value is then (usually) transferred/stored into the database.  
_System Settings_ are the **same** settings but in the UI of the admin dashboard. They are read in from the DB (which maybe already have been initially set by the Environment Variables) and most settings can be set by a system administrator at runtime.

Once set in the UI, the System Settings are stored persistently in the database with a marker that they have been changed via the UI (in a database column). After a MS restart (which can often happen, either automatically or manually), the "new" Environment Variables are not used if a System Administrator has previously set them manually via the UI. (It is still possible that the Environment Variables override existing values for a specific setting in the database if this settings has been set via Environment Variables in a previous MS run.)

### Set Environment Variables 

Environment Variables can be set in multiple ways:
- on the command line with the Node.js start
- in docker with `-e` or in docker compose
- with `.env` files 

> [!IMPORTANT]
> Since the Environment Variables are read in at startup of the MS and stored persistently in the database, this could cause conflicts if the same setting has been set in a previous run of the MS. Reason: the database is not deleted for a restart. Therefore, the value of the setting is not empty.   
If the setting has been previously set with Environment Variables, the "new" Environment Variables will override the value. If a System Administrator has set a setting in the UI, the "new" Environment Variables will be discarded.


### Read Env/System Settings in the Frontend from `PROCEED_PUBLIC_` Variables

There are situation where the frontend changes based on settings of the MS. For example, the execution views will not be shown if it is not activated. These settings available in the frontend begin with `PROCEED_PUBLIC_`.To read in the settings in the frontend, us the following code:
 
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

### Configurable Values of Environment Variables and System Settings

> *_Read-Only_: these configuration values are not changeable at runtime in the System Settings anymore, because they would require to restart the MS and probably delete all data in the DB as well. They can be only set at startup with environment variables. 

| Config Key | Default Value | Type and Values | Explanation| Read-Only* |
| --- | --- | --- | --- | --- |
| `PROCEED_PUBLIC_ PROCESS_DOCUMENTATION` | "TRUE" | Boolean: "TRUE" or "FALSE" | Activates the functionalities for process modelling |  |
| `PROCEED_PUBLIC_ PROCESS_AUTOMATION` | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the functionalities for process execution |  |
| `PROCEED_PUBLIC_ CONFIG_SERVER` | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the functionalities for the production machine configuration server |  |
| --- |
| `PROCEED_PUBLIC_ MAILSERVER_ACTIVE` | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the possibility for using a mail server in PROCEED (if the connection settings are correct). |  |
| `MAILSERVER_URL` | "" | String | The URL of the SMTP server to send mails. <br><br>_Dependencies:_ PROCEED_PUBLIC_MAILSERVER_ACTIVE == true |
| `MAILSERVER_PORT` | "465" | Number | The PORT of the SMTP server to send mails. We use SMTP with encryption to connect to the mail server. <br><br>_Dependencies:_ PROCEED_PUBLIC_MAILSERVER_ACTIVE == true |  |
| `MAILSERVER_MS_DEFAULT_ MAIL_ADDRESS` | "" | String | The mail address for the general, administrative, user-independent mails of the MS. E.g. "no-reply@proceed-labs.org" for registration mails. <br><br>_Dependencies:_ PROCEED_PUBLIC_MAILSERVER_ACTIVE == true |  |
| `MAILSERVER_MS_DEFAULT_ MAIL_PASSWORD` | "" | String | The password for the general mail address of the MS. <br><br>_Dependencies:_ PROCEED_PUBLIC_MAILSERVER_ACTIVE == true |  |
| --- |
| `PROCEED_PUBLIC_IAM_ACTIVE` | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates the identity and access management, so that 1. users can register and login, 2. organizations with multiple users and roles/rights can be created. If deactivated (false), resources like processes are created under the default user "Admin". | X |
| `PROCEED_PUBLIC_ IAM_LOGIN_MAIL_ACTIVE` | "FALSE" | Boolean: "TRUE" or "FALSE" | Activates that users can login and register via mail. (Mail server settings must be set.) <br><br>_Dependencies:_ PROCEED_PUBLIC_IAM_ACTIVE == true |  |
| `PROCEED_PUBLIC_ IAM_LOGIN_USER_ PASSWORD_ACTIVE` | "TRUE" | Boolean: "TRUE" or "FALSE | Activates that users can login and register via username and password. <br><br>_Dependencies:_ PROCEED_PUBLIC_IAM_ACTIVE == true |  |
| `PROCEED_PUBLIC_ IAM_PERSONAL_SPACES_ACTIVE` | "TRUE" | Boolean: "TRUE" or "FALSE | Activates that users have their own personal space. (Besides being in multiple organizational spaces.) <br><br>_Dependencies:_ PROCEED_PUBLIC_IAM_ACTIVE == true | X |
| `PROCEED_PUBLIC_ IAM_ONLY_ONE_ ORGANIZATIONAL_SPACE` | "FALSE" | Boolean: "TRUE" or "FALSE" | Only one Organizational Space is allowed in PROCEED MS. (Also no Personal Spaces.) This is useful for local deployment in a company. The organization information is defined in a seed file. It is not possible to switch to another Space. <br><br>_Dependencies:_ PROCEED_PUBLIC_IAM_ACTIVE == true | X |
| --- |
| `SCHEDULER_TOKEN` |  | String | A unique, secret token that the scheduler uses for triggering the tasks from outside. Main reason: for the cloud deployment, the scheduler is external and needs to trigger the tasks from outside. |  |
| `SCHEDULER_INTERVAL` | "0 3 * * *" | String with cron values | Sets the time when the [Scheduler](PROCEED-MS-Scheduler) must run. Default: every day at 3am. |  |
| `SCHEDULER_JOB_ DELETE_INACTIVE_GUESTS` | 30 | Days as Integer | The timeout for deleting inactive guest accounts. |  |
| `SCHEDULER_JOB_ DELETE_OLD_ARTIFACTS` | 7 | Days as Integer | The timeout for deleting artifacts with a ref counter of 0.  |  |


MS_ENABLED_RESOURCES=['Process', 'Folder', 'GanttChart']

- MQTT Server

## System Settings


PROCEED_PUBLIC_PROCESS_DOCUMENTATION -> Unter-Einstellungen: 'Process', 'Folder', 'GanttChart'
- weitere einstellungen

- wie werden Funktionlitäten/Resourcen aktiivert oder deaktiviert?
- wie handhaben wir unter-einstellungen
- sollten wir wirklich zw. env- und system-variablen unterscheiden? wieso? -> oder gleich?

 Resourcen src/management-system-v2/lib/ability/caslAbility.ts


## Settings in Personal Spaces


- profile/space settings: 
  - firstName, lastName, username, email, _phoneNumber_, _profileImage_ (image), currency format, time format, - user-specific UI settings: current browser settings RESET Button
 
- general settings:  
 - Org Setting: spaceName, description, _contactPhoneNumber_, _contactMail_, _spaceImage_ (logo), _owners_ (owner) 
 - enable/disable Views
 - Validation Rules
- view-specific settings
  - Process Viewer, Editor
  - Gantt Editor
  - Automation
  - Config Server: rename Config Server to TDS


- Wie werden Space-Einstellungen in Orga-Space genannt? -> Setting, sehen aber meistens nur Admins
  - Settings für den Personal Space:  Zahnrad in der My Spaces Liste und neben dem Spaces-Auswahl-Dialog oben => gleiche Einstellungen wie für Org-Spaces 
- No-IAM: würde bedeuten nur ein Personal Space, aber Logo sollte verändert werden können?
  - => alle müssen alles sehen, alle sind der selbe nutzer
  - => in issue: logo von proceed überschreiben mit mercedes
  - idee: alle in ein org space als gast-nutzer; jeder ist ein neuer gast -> keine rechte und rollen - alle sehen alles. man sieht allerdings, wer welche dateien angelegt hat

- wie https:hosting bei mercedes? -> nginx mit in docker-compose?


## Settings in Organizational Spaces



## User-specific Device Settings

Some view-related settings can be very device-specific. For example, users often don't want to have the same wide table view on a wide screen and a small smartphone. For this reason, some settings are stored in the _localstorage_ of the browser:  

_Original:_
```
{
    "icon-view-in-process-list":false,
    "icon-view-in-user-list":false,
    "icon-view-in-role-list":false,
    "columns-in-table-view-process-list":[
        {"name":"Favorites","width":40},
        {"name":"Name","width":"auto"},
        {"name":"Description","width":"auto"},
        {"name":"Last Edited","width":"auto"}],
    "role-page-side-panel":{"open":false,"width":300},
    "user-page-side-panel":{"open":false,"width":300},
    "process-meta-data":{"open":false,"width":300},
    "tech-data-open-tree-items":[
        {   "id":"b24a8db4-5497-4743-bfb3-61ad984f048e",
            "open":["b24a8db4-5497-4743-bfb3-61ad984f048e|config","bb73f6be-c2c0-435f-9fc8-16ae58f195a3|machine-config","5825ff3c-abe9-49ea-a389-39e979bb51a5|target-config"]
        }],
    "tech-data-editor":{"siderOpen":true,"siderWidth":300}
}
```


