# Zimbra Organisation Chart

An organizational chart is a diagram that shows the structure of an organization and the relationships and relative ranks of its parts and positions/jobs.

* Represent the Global Address book as an organization chart.
* Search for any user and get the hierarchy from that point.
* Available on the Modern UI as a zimlet.
* Coming soon to ZCO!
* Select users and populate the composer.

## Prerequisites
* Ensure that the domain has GALsync configured.
* The users' profile picture needs to be populated.

## Installation
`Ubuntu 16/18`
```
apt-get update
apt-get install zimbra-zimlet-org-chart
```
As `zimbra` user, restart mailbox service:
```
su - zimbra
zmmailboxdctl restart
```

## Configuration Requirements
As a `zimbra` user, modify the GAL attribute map (`zimbraGalLdapAttrMap` attribute) and add the manager field. Ensure that you restart the mailboxd service.

```
zmprov mcf +zimbraGalLdapAttrMap manager=manager
zmmailboxdctl restart
```

## Creating Hierarchy
The Organisation Hierarchy feature is now enabled on the system. The Administrator will need CLI access to create the hierarchy and assign a manager to the users. 

Assume the following for this example scenario:

* Users - `steve@example.com`, `jane@example.com` and `jack@example.com`.
* Galsync - `galsync@example.com`
* Scenario
** Manager - `jane@example.com`
** Team Members - `steve@example.com` and `jack@example.com`

As `zimbra` user, execute the following commands:
```
zmprov ma steve@example.com manager uid=jane,ou=people,dc=example,dc=com
zmprov ma jack@example.com manager uid=jane,ou=people,dc=example,dc=com
zmgsautil forceSync -a galsync@example.com -n InternalGAL
```

Login to Modern Web App through `jack@example.com` and navigate to the Org Char tab under Contacts (`Contact > Org Chart`). The organization hierarchy will be displayed for Jack.

Some of the other fields in the display are:

* Display Name
* Profile Photo
* Title
* Phone (`telephoneNumber` attribute)
* [.line-through]#Department#

The org-chart also has `check-boxes` to select the email address and directly populate the "TO" field in the new mail composer.

image::https://github.com/zdocs/randompages/blob/1cd8ae6051ebcd89f2f8d39ef24269d300888231/select%20and%20compose.png[Org Chart with Compose]

