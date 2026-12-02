# Delegated Administration

## Goal

The goal of this stage was to create a separate administrative account and give it only the permissions required for specific Active Directory tasks.

Instead of making the account a full Domain Administrator, limited permissions were delegated to it.

This follows the principle of least privilege.

---

## Administrative Account

A separate administrative user was created:

`ITAdmin`

This account is different from the normal IT user account.

`Testuser` represents a regular IT employee.

`ITAdmin` represents an account used only for administrative tasks.

---

## Administrative Security Group

A security group was created:

`IT-Admin`

The account:

`ITAdmin`

was added as a member of this group.

The purpose of using a group instead of assigning permissions directly to the user is to make administration easier.

Future administrator accounts can be added to `IT-Admin` without having to configure the same permissions again.

---

## Delegating Control

The `Lab-Users` Organizational Unit was selected in Active Directory Users and Computers.

The Delegation of Control Wizard was used to give the `IT-Admin` group limited administrative permissions.

The following tasks were delegated:

- Create, delete and manage user accounts
- Reset user passwords
- Force users to change their password at the next logon

The delegation applies specifically to:

`Lab-Users`

This means that the permissions are limited to that part of Active Directory.

---

## Least Privilege

The goal was to avoid giving `ITAdmin` unnecessary administrative privileges.

The account should be able to perform common user-management tasks without having full control over the domain.

The intended access model is:

```text
ITAdmin
  ↓
IT-Admin
  ↓
Delegated Control
  ↓
Lab-Users
```

This allows the administrator to perform tasks such as:

- Creating users
- Managing users
- Resetting passwords

without automatically receiving permissions to:

- Administer the entire domain
- Modify Domain Admins
- Control DNS
- Modify all Group Policies
- Administer the Domain Controller itself

---

## Domain Controller Access

During testing, `ITAdmin` was not able to log on interactively to `DC01`.

This was intentionally not changed.

The lab design was adjusted so that delegated administrators do not require direct desktop access to the Domain Controller.

Instead, administrative tools should be used remotely from a dedicated management workstation.

This helps separate normal administration from highly privileged Domain Controller access.

---

## Administrative Access Model

The current design separates different privilege levels.

```text
Testuser
  ↓
Regular IT user
  ↓
IT resources
```

```text
ITAdmin
  ↓
Delegated administrator
  ↓
User-management permissions
  ↓
No direct Domain Controller logon
```

```text
Domain Administrator
  ↓
Full administrative privileges
  ↓
Domain Controller / Active Directory / DNS / GPO administration
```

This reduces the need to use highly privileged accounts for everyday administrative tasks.

---

## Planned Administrative Workstation

The next stage of the lab will introduce a dedicated administrative workstation:

`ADMIN01`

This machine will be joined to the `itlab.test` domain.

Remote Server Administration Tools (RSAT) will be installed so that `ITAdmin` can manage Active Directory remotely.

The intended model is:

```text
ITAdmin
  ↓
ADMIN01
  ↓
RSAT / Active Directory Users and Computers
  ↓
DC01
```

This will allow delegated administration without requiring `ITAdmin` to log directly into the Domain Controller.

---

## Result

At this stage, the lab includes:

- A separate administrative account
- A dedicated administrative security group
- Delegated permissions on `Lab-Users`
- Password-reset permissions
- User-management permissions
- Separation between regular users and administrative accounts
- Reduced reliance on Domain Administrator privileges
- A plan for remote administration through a dedicated admin workstation
