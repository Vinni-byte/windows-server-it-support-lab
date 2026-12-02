# Administrative Workstation and RSAT

## Goal

The next stage of the lab is to create a dedicated administrative workstation for delegated Active Directory administration.

The workstation will be named:

`ADMIN01`

The purpose of `ADMIN01` is to allow the `ITAdmin` account to perform administrative tasks without logging directly into the Domain Controller.

---

## Why a Separate Admin Workstation

The lab currently separates regular users from administrative accounts.

`Testuser` is used as a normal IT department account.

`ITAdmin` is used for delegated administrative tasks.

Instead of allowing `ITAdmin` to log directly into `DC01`, the plan is to manage Active Directory remotely from a dedicated workstation.

The intended model is:

```text
ITAdmin
  ↓
ADMIN01
  ↓
RSAT
  ↓
DC01
```

This follows the principle of least privilege and reduces unnecessary direct access to the Domain Controller.

---

## Planned Configuration

The next steps are:

1. Create a new Windows 11 virtual machine.
2. Name the computer `ADMIN01`.
3. Configure it for the internal lab network.
4. Join it to the `itlab.test` domain.
5. Install Remote Server Administration Tools (RSAT).
6. Log in using `ITAdmin`.
7. Open Active Directory Users and Computers remotely.
8. Test the delegated permissions configured on `Lab-Users`.

---

## Planned Delegation Test

The `ITAdmin` account should be able to perform the tasks that were delegated earlier, including:

- Create user accounts inside `Lab-Users`
- Manage user accounts
- Reset user passwords
- Force password changes at next logon

At the same time, the account should not have unrestricted Domain Administrator privileges.

---

## Expected Result

After `ADMIN01` is configured, `ITAdmin` should be able to manage users remotely through RSAT without requiring direct interactive access to `DC01`.

This will demonstrate:

- Remote Active Directory administration
- Delegated permissions
- Separation of administrative roles
- Principle of least privilege
- Reduced direct access to the Domain Controller
