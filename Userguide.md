# User guide

The application must be running before completing these steps. See the
[Docker guide](Docker) for startup instructions.

## Create a user

Sign in to the Django administration with a superuser account.

[[images/start_page.png]]

Create a group for users who enter results.

[[images/user_and_groups.png]]

Use a descriptive name such as `Result editor` and grant only the permissions
required for the user's tasks, for example permissions for disciplines,
events, members, and results.

[[images/group_permissions.png]]

Create the user, then add the user to the group. The user also needs the
permission to access the administration site.

[[images/add_user.png]]

Do not give ordinary users superuser status.

[[images/add_permissions_to_user.png]]


## Add club details

Enter the club details used on public pages and reports.

[[images/add_club.png]]

## Import disciplines

Prepare `src/import/disciplines_distance.csv`, then use **Disciplines
distance** in the administration site and choose **Import CSV with
disciplines**.

In the Admin area click on disciplines distances and then on "Import CSV with disciplines"

For time-based disciplines, prepare `src/import/disciplines_time.csv` and use
the corresponding **Disciplines time** import action.

## What is a member?

A member is a club member who has one or more recorded results.

## Discipline categories

There are two categories:

- **Distance discipline:** the result is a time, for example 800 metres.
- **Time discipline:** the result is a distance, for example one hour.

## CSV formats

The import files use semicolons as separators and do not require a header row.

### Distance discipline

```text
minimum time (hh:mm:ss);maximum time (hh:mm:ss);distance name
00:01:40;00:05:00;800 metres
```

### Time discipline

```text
minimum distance in metres;maximum distance in metres;time discipline name
8000;21000;1 hour
```

