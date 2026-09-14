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

Prepare `import/disciplines_distance.csv` on the local computer, then open
**Disciplines distance** in the administration site and choose **Import CSV
with disciplines**. Select the local file in the browser and upload it.

In the Admin area click on disciplines distances and then on "Import CSV with disciplines"

For time-based disciplines, prepare `import/disciplines_time.csv` and use the
corresponding **Disciplines time** import action. The CSV file remains on the
local computer; it is uploaded through the browser and does not need to be
copied into the Docker container.

## Import data from CSV files

All CSV imports use a semicolon (`;`) as the separator. Files must not contain
a header row. Import the basic data before importing results:

1. **Age groups:** use `import/age_groups.csv` in **Age groups** with
	**Import CSV with age groups**.
2. **Disciplines:** import distance and time disciplines as described above.
3. **Events:** use `import/events.csv` in **Events** with **Import CSV
	with events**.
4. **Members:** use `import/member.csv` in **Members** with **Import CSV
	with member**.
5. **Results:** import distance and time results after the referenced event,
	member, discipline, and age group already exist.

The import checks the referenced event by date and location. It checks a
member by first name, last name, sex, and year of birth.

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

### Age groups

```text
age;male age group;female age group
50;M50;W50
```

### Events

```text
date;location;website;note
1999-10-30;Burghausen;;Waldlauf
```

The date must use the format `YYYY-MM-DD`.

### Members

```text
first name;last name;sex;year of birth
firstname1;lastname1;w;1950
```

The sex value must be `w` or `m`.

### Distance results

Use **Result distances** in the administration site and choose **Import CSV
with distance results**.

```text
distance discipline;result time;first name;last name;sex;year of birth;event date;event location
15 Kilometer;1:01:35;firstname1;lastname1;w;1950;1999-10-30;Burghausen
```

The result time uses the format `hh:mm:ss`. The referenced distance
discipline, event, member, and age group must already exist.

### Time results

Use **Result times** in the administration site and choose **Import CSV with
time results**.

```text
time discipline;result distance in metres;first name;last name;sex;year of birth;event date;event location
1 Stunde;10000;firstname1;lastname1;w;1950;1999-10-30;Burghausen
```

The result distance must be an integer in metres. The referenced time
discipline, event, member, and age group must already exist.

