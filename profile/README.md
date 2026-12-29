# Pfadi Unspunne
This organisation contains all the repositories for the Pfadi Unspunne.

For more information read the [docs](https://github.com/Pfadi-Unspunne/docs)

## Registration System

The registration system handles the registrations for our activities. Leaders
create an activity, choose who is invited and the parents are notified by
email. With a personal link they can register or unregister their children in
just a few clicks, no account required.

### Features

- **Activities:** Create activities with a description, start and end date and
  invite participants directly or through saved filters.
- **Email notifications:** Parents receive an email with all details and a
  personal registration link.
- **Registration:** Parents register or unregister each of their children and
  can leave a remark, e.g. allergies or a late arrival.
- **Overview:** Leaders see at a glance who is registered and who has not
  responded yet.
- **Participant management:** Manage participants and parents and link them
  together.
- **Admin area:** Manage leaders, roles, levels (Stufen) and filters. New
  leaders receive an invite link to set their password.

### Screenshots

#### Activity overview

![Activity overview](assets/activity-overview.png)

#### Email notification

![Email notification](assets/email.png)

#### Registration

| Desktop | Mobile |
| --- | --- |
| ![Registration desktop](assets/registration-desktop.png) | ![Registration mobile](assets/registratin-mobile.png) |

### Repositories

| Repository | Description |
| --- | --- |
| [registration-system-api](https://github.com/Pfadi-Unspunne/registration-system-api) | API built with NestJS, Prisma and MariaDB |
| [registration-system-frontend](https://github.com/Pfadi-Unspunne/registration-system-frontend) | Frontend built with Vue 3 and Vite |
