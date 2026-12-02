# File Shares and Permissions

## Goal

The goal of this stage was to create department-based network shares and control access using both SMB Share Permissions and NTFS permissions.

The two department shares created were:

`\\DC01\IT`

and:

`\\DC01\HR`

---

## IT Share

The IT folder was created at:

`C:\Shares\IT`

The folder was shared as:

`\\DC01\IT`

The security group:

`IT-Users`

was granted access.

### Share Permissions

`IT-Users` was given:

- Read
- Change

The default `Everyone` entry was removed.

### NTFS Permissions

`IT-Users` was given:

- Modify
- Read & execute
- List folder contents
- Read
- Write

Inheritance was disabled on the IT folder so that unnecessary permissions inherited from the parent folder could be removed.

---

## HR Share

The HR folder was created at:

`C:\Shares\HR`

The folder was shared as:

`\\DC01\HR`

The security group:

`HR-Users`

was granted access.

### Share Permissions

`HR-Users` was given:

- Read
- Change

The default `Everyone` entry was removed.

### NTFS Permissions

`HR-Users` was given Modify access.

This allows HR users to:

- Read files
- Create files
- Modify files
- Delete files
- Create folders

Inheritance was disabled so that only the required principals remained on the folder.

---

## Permission Structure

The final model was based on security-group membership instead of assigning permissions directly to individual users.

```text id="cn40iw"
Testuser
  ↓
IT-Users
  ↓
\\DC01\IT
```

and:

```text id="8nqd8k"
HRUser
  ↓
HR-Users
  ↓
\\DC01\HR
```

`GuestUser` was not added to either department group.

---

## Access Testing

The shares were tested from `CLIENT01` using different domain accounts.

### Testuser

`Testuser` was able to access:

`\\DC01\IT`

and create files inside the folder.

Access to:

`\\DC01\HR`

was denied.

### HRUser

`HRUser` was able to access:

`\\DC01\HR`

and create files inside the folder.

Access to:

`\\DC01\IT`

was denied.

### GuestUser

`GuestUser` was denied access to both:

`\\DC01\IT`

and:

`\\DC01\HR`

---

## Verification Result

| User | IT Share | HR Share |
|---|---|---|
| Testuser | Allowed | Denied |
| HRUser | Denied | Allowed |
| GuestUser | Denied | Denied |

This confirmed that access was being controlled by department security groups.

---

## Share Permissions vs NTFS Permissions

This stage also demonstrated that network access is controlled by two permission layers:

1. SMB Share Permissions
2. NTFS Permissions

A user must pass both layers in order to access a shared folder successfully.

Using both layers allows access to be restricted more precisely.

---

## Inheritance

Initially, some permissions were inherited from the parent folder.

Inheritance was disabled on the department folders so that permissions could be managed directly.

After converting inherited permissions into explicit permissions, unnecessary entries such as general `ITLAB\Users` permissions were removed.

The department folders were left with only the required administrative and department-specific permissions.

---

## Result

At this stage, the lab had:

- Separate IT and HR network shares
- Department-based access control
- SMB Share Permissions
- NTFS permissions
- Controlled permission inheritance
- Positive and negative access testing
- Group-based resource access
