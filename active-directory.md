# Active Directory domain and a group policy

Active Directory keeps user accounts and rules in one place. A person can sign in on any computer in the domain, and one policy applies to everyone in a department.

The lab uses the domain name `corp.local`. For a real company, use a subdomain of a name it owns, such as `ad.example.com`.

## 1. Create the domain controller

1. Install Windows Server in a virtual machine.
2. Give it a fixed IP address. The other computers will use it as their DNS server.
3. In **Server Manager > Add roles and features**, install **Active Directory Domain Services**.
4. Click the notification flag and choose **Promote this server to a domain controller**.
5. Select **Add a new forest**, enter `corp.local`, and keep **DNS server** and **Global Catalog** on.
6. Set a recovery (DSRM) password and store it safely. The server restarts when it is done.

A warning that a DNS delegation cannot be created is normal here, because `corp.local` has no parent zone.

## 2. Add a department, a group and a user

Open **Active Directory Users and Computers**:

1. Create an organizational unit called `IT`.
2. Inside it, create a security group called `IT_Users`.
3. Create a user in the same unit. Keep "User must change password at next logon" on.
4. Add the user to `IT_Users`.

Give access rights to groups, not to single users. When someone changes jobs, you only change their groups.

## 3. Join a computer to the domain

1. On the client, set the DNS server to the domain controller's address. Without this the client cannot find the domain.
2. Join the domain and restart:

   ```powershell
   Add-Computer -DomainName corp.local -Restart
   ```

3. Sign in with the new domain account.

## 4. Apply a group policy

This example blocks the command prompt for the `IT` unit, because the result is easy to see.

1. Open **Group Policy Management**, right-click the `IT` unit and create a new policy linked to it.
2. Edit it and go to **User Configuration > Policies > Administrative Templates > System**.
3. Enable **Prevent access to the command prompt**. Leave script processing allowed, so that logon scripts still work.
4. On the client, sign out and sign in again.

## 5. Check the result

Open the command prompt as the domain user. Windows should say that the administrator has disabled it.

To see which policies apply, run this in PowerShell:

```powershell
gpresult /r
```

## If something does not work

| Problem | What to check |
| --- | --- |
| The client cannot find the domain | Its DNS server is the domain controller. `nslookup corp.local` should return the controller's address. |
| The policy does not apply | The user account is inside the `IT` unit. Being in the `IT_Users` group alone is not enough. |
| Sign-in fails because of the time | The clocks on the client and the controller differ by more than five minutes |
