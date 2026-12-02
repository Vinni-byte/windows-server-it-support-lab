# Users, Groups and Organizational Units

## Goal

The goal of this stage was to create a simple organizational structure inside Active Directory and use security groups to control access based on user roles.

---

## Organizational Units

I created the following Organizational Units inside `itlab.test`:

- `Lab-Users`
- `Lab-Groups`
- `Lab-Workstations`

These OUs were used to separate different types of Active Directory objects.

`Lab-Users` contains user accounts.

`Lab-Groups` contains security groups.

`Lab-Workstations` contains client computers.

This structure makes it easier to apply policies and permissions to the correct type of object.

---

## User Accounts

Several domain users were created for testing different roles.

### Testuser

`Testuser` represents a regular user working in the IT department.

The account was placed inside:

`Lab-Users`

### HRUser

`HRUser` represents a regular HR employee.

The account was placed inside:

`Lab-Users`

### GuestUser

`GuestUser` was created as a user without membership in either the IT or HR security groups.

This account was used to test what happens when a user does not have access to department resources.

### ITAdmin

`ITAdmin` was created as a separate administrative account.

The purpose of this account is to perform delegated administrative tasks without giving the user full Domain Administrator privileges.

---

## Security Groups

Security groups were created inside:

`Lab-Groups`

### IT-Users

`IT-Users` represents users belonging to the IT department.

`Testuser` was added as a member of this group.

### HR-Users

`HR-Users` represents users belonging to the HR department.

`HRUser` was added as a member of this group.

### IT-Admin

`IT-Admin` was created for delegated administrative access.

`ITAdmin` was added as a member of this group.

---

## Group-Based Access Model

Instead of assigning permissions directly to individual users, permissions were assigned to security groups.

The structure used in the lab is:

```text
User
  ↓
Security Group
  ↓
Resource or Permission
```

For example:

```text
Testuser
  ↓
IT-Users
  ↓
IT resources
```

and:

```text
HRUser
  ↓
HR-Users
  ↓
HR resources
```

This makes administration easier because users can be added to or removed from groups without changing permissions directly on every resource.

---

## Workstation Organization

The Windows 11 client:

`CLIENT01`

was placed inside:

`Lab-Workstations`

This allows computer-based Group Policies to be applied specifically to workstations in the lab.

---

## Current Active Directory Structure

```text
itlab.test
│
├── Lab-Users
│   ├── Testuser
│   ├── HRUser
│   ├── GuestUser
│   └── ITAdmin
│
├── Lab-Groups
│   ├── IT-Users
│   ├── HR-Users
│   └── IT-Admin
│
└── Lab-Workstations
    └── CLIENT01
```

---

## Result

At this stage, the Active Directory environment had:

- Separate OUs for users, groups and workstations
- Multiple domain user accounts
- Department-based security groups
- Group-based access management
- A separate administrative account
- A structure ready for Group Policy and resource permissions
