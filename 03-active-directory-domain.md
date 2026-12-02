# Active Directory Domain

## Goal

The goal of this stage was to turn `DC01` into a Domain Controller and create a functional Active Directory domain for the lab.

The domain used in this project is:

`itlab.test`

---

## Installing Active Directory Domain Services

I installed the Active Directory Domain Services role on `DC01`.

After the role was installed, the server was promoted to a Domain Controller and a new forest was created using:

`itlab.test`

This made `DC01` responsible for authentication and directory services inside the lab environment.

---

## DNS Configuration

Because Active Directory relies heavily on DNS, `DC01` was also configured as the DNS server for the internal lab network.

The internal interface uses:

`192.168.56.10`

and the client systems use this address as their preferred DNS server.

---

## Multi-Homed Domain Controller Issue

`DC01` has two network adapters:

- NAT adapter for Internet connectivity
- Internal adapter for communication with lab clients

This initially caused DNS to register both IP addresses for the Domain Controller.

The NAT address:

`10.0.2.15`

should not be advertised to domain clients.

To correct this, I disabled DNS registration on the NAT adapter and removed the incorrect DNS record.

The internal address:

`192.168.56.10`

was kept as the valid Domain Controller address.

After the changes, DNS queries for:

`dc01.itlab.test`

returned only:

`192.168.56.10`

---

## DNS Verification

DNS was verified using tools such as:

`nslookup`

and:

`dcdiag /test:dns`

The final result confirmed that the `itlab.test` domain passed the DNS test.

---

## Windows 11 Client Configuration

A Windows 11 client was created and configured with:

Computer name:

`CLIENT01`

IP address:

`192.168.56.20`

Subnet mask:

`255.255.255.0`

DNS server:

`192.168.56.10`

The default gateway was left blank because the client only needed access to the internal lab network.

---

## Joining the Domain

`CLIENT01` was joined to:

`itlab.test`

After restarting the client, domain authentication was tested successfully.

The following commands were used to verify the login:

`whoami`

Result:

`itlab\administrator`

and:

`echo %logonserver%`

Result:

`\\DC01`

This confirmed that the client was authenticating against the Domain Controller.

---

## Result

At this point, the lab had a functional Active Directory environment with:

- One Domain Controller
- Active Directory Domain Services
- DNS
- A working domain: `itlab.test`
- A Windows 11 domain-joined client
- Successful domain authentication
- Correct DNS registration for the internal Domain Controller address
