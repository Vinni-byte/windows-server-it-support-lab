# Group Policy

## Goal

The goal of this stage was to use Group Policy to centrally control user and computer behavior inside the Active Directory environment.

The lab includes both user-based and computer-based policies.

---

## User-Based Group Policy

A Group Policy Object was created and linked to:

`Lab-Users`

The GPO was named:

`LAB - Disable Control Panel`

The following setting was enabled:

`User Configuration → Policies → Administrative Templates → Control Panel → Prohibit access to Control Panel and PC settings`

This policy prevents users inside `Lab-Users` from accessing Control Panel and Windows Settings.

The policy was tested on `CLIENT01` using:

```cmd
gpupdate /force
```

After the policy update completed, access to Control Panel and Settings was blocked successfully.

This demonstrated that User Configuration follows the user account.

---

## Computer-Based Group Policy

A second GPO was created and linked to:

`Lab-Workstations`

The GPO was named:

`LAB - Logon Banner`

The following settings were configured:

`Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options`

The logon title was set to:

`IT LAB - Authorized Access Only`

The logon message was configured to display an authorization notice before sign-in.

After running:

```cmd
gpupdate /force
```

and restarting the client, the banner appeared before the Windows sign-in screen.

This demonstrated that Computer Configuration follows the computer object rather than the user.

---

## Automatic Drive Mapping

Group Policy Preferences were used to automatically map department network drives.

### IT Drive

A GPO was created for the IT department.

The mapped drive configuration was:

`I:` → `\\DC01\IT`

Label:

`IT Share`

The mapping was configured using:

`User Configuration → Preferences → Windows Settings → Drive Maps`

Item-level targeting was enabled and restricted to the security group:

`IT-Users`

As a result, only users who are members of `IT-Users` receive the IT drive.

---

## HR Drive

A second mapped drive was created for the HR department.

The configuration was:

`H:` → `\\DC01\HR`

Label:

`HR Share`

Item-level targeting was restricted to:

`HR-Users`

As a result, only users who are members of the HR security group receive the HR drive.

---

## Verification

The drive mappings were tested using different domain accounts.

The result was:

| User | IT Drive | HR Drive |
|---|---|---|
| Testuser | Yes | No |
| HRUser | No | Yes |
| GuestUser | No | No |

This confirmed that Group Policy Preferences and item-level targeting were applying the correct resources based on security-group membership.

---

## Key Concept

The lab demonstrated the difference between where a GPO is linked and who actually receives a specific setting.

For example, the drive-mapping GPO can be linked to `Lab-Users`, while item-level targeting ensures that only the correct security group receives the mapped drive.

This allows centralized management without creating separate policies for every individual user.

---

## Result

At this stage, Group Policy was used to:

- Restrict user access to Control Panel and Settings
- Display a computer-based logon banner
- Automatically map department network drives
- Apply settings based on security-group membership
- Demonstrate the difference between User Configuration and Computer Configuration
- Use item-level targeting for more precise policy application
