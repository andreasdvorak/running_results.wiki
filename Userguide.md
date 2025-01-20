# Get startet
If the software is running you need to perform some tasks to use it.
## Create a user
To create a group and user you need to login with the admin account.

[[images/start_page.png]]

At first create a group with permissions to add results.

[[images/user_and_groups.png]]

Name: normal

alle Permissions
- for discipline time
- event
- member
- result distance
- result time

[[images/group_permissions.png]]

Then add a user to the group.

[[images/add_user.png]]

Now add the group to the user. The user needs the permission to login to the admin page. Add the group normal.

[[images/add_permissions_to_user.png]]


## Add club detail
To customize the software add the club details.

[[images/add_club.png]]

## Import disciplines distances
Customize the file import/disciplines_distance.csv

## Import disciplines distances
Customize the file import/disciplines_time.csv

# What is member?
A member ist a person ( club member ) with results.

# Two categories of disciplines
There are to categories of disciplines
* category distance with the value time
* category time with the value distance

# Import disciplines
## discipline distance
To import disciplines with the category distance you need the following csv format:

minimum time (hh:mm:ss);maximum time (hh:mm:ss);name of distance

e.g.
00:01:40;00:05:00;800 Meter

## discipline time
To import disciplines with the category time you need the following csv format:

minimum distance in meter;maximum distance in meter;name of time discipline

e.g.
8000;21000;1 hour

