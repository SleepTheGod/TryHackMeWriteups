# TRYHACKME --- OSIRIS

Reorganized walkthrough based on the supplied notes. Screenshot
references are preserved and the sequence is clarified. The source warns
that target and attacker IP addresses may differ between runs.

> **Scope:** This rewrite explains the findings and attack-chain 
> concepts. It does not reproduce operational instructions for evading
> Defender, deploying reverse shells, dumping credentials, weakening
> remote-access controls, or compromising the domain controller.

## 1. Initial access and connectivity

The opening section validates that OSIRIS can retrieve a transferred
text file and make an outbound connection. The screenshots document the
attacker-side HTTP service, test files, packet capture, and transfer
process. A callback confirms network reachability; it does not alone
prove an interactive session or elevated privileges.

![HTTP
server](https://github.com/user-attachments/assets/47a4fc6e-acfd-415a-ad1a-158f0da60747)

![Test transfer
file](https://github.com/user-attachments/assets/51327ae4-33b9-45bc-a005-bcb98813e021)

![PowerShell connectivity
test](https://github.com/user-attachments/assets/67f153c4-4300-41ab-8ed3-2dffdd1b5204)

![Packet
capture](https://github.com/user-attachments/assets/096eed3c-d558-4d6e-b64b-c0d1b5b96128)

![TFTP
transfer](https://github.com/user-attachments/assets/0603be1a-64bb-4a71-a965-9e9fbd1118e6)

The next screenshots show the later callback and an interactive Windows
command session. The original notes describe packing and transferring a
Windows network utility; the implementation is omitted here.

![Listener
setup](https://github.com/user-attachments/assets/f82ff1f2-2290-4083-b773-66ce8198f519)

![Packed utility
evidence](https://github.com/user-attachments/assets/0a3f0214-c323-48e1-ad13-d8a614d644fc)

![Transfer
file](https://github.com/user-attachments/assets/55601d6a-6c42-4040-b3cc-b675cac3f58f)

![Second
transfer](https://github.com/user-attachments/assets/f5a04ed9-b610-4438-ae99-c4a6e4611a1e)

![Interactive
session](https://github.com/user-attachments/assets/b40f1928-8c9f-42a9-818d-2b728bcf17cf)

## 2. Host and user enumeration

With a session established, the author inspects the current user, host,
and system configuration.

![User
enumeration](https://github.com/user-attachments/assets/aa232d57-b707-4503-96d9-974112a84a3e)

![Host
enumeration](https://github.com/user-attachments/assets/b202e57f-d564-4fa7-8e87-8f0dfcda36b0)

![System
information](https://github.com/user-attachments/assets/1e07c498-b857-4262-86db-85f28611e407)

The source notes that the session tool did not display the full Desktop
directory listing, so the directory was inspected separately.

![Desktop
listing](https://github.com/user-attachments/assets/84b08efb-eb54-40bc-812f-40a49cfa30ff)

![VPN
shortcut](https://github.com/user-attachments/assets/4cef030f-79cd-490a-973a-aa6b1e05b598)

## 3. The `C:\script` directory

A notable discovery is `C:\script`, which contains:

-   `copyprofile.cmd`
-   `update.vbs`

The original access-control output shows that `OSIRIS\\scheduler` has
full control over both files, while the built-in Users group has read
access. The batch file downloads a VPN profile archive and copies its
contents into the IVPN Client installation directory. The VBScript logs
an update event. The author also notices the hostname
`vpn.windcorp.thm`.

This is important because a privileged update process can become a
security boundary failure if a lower-privileged account can influence
files later consumed by a privileged service. The relevant questions are
who can modify the update inputs, which identity runs the update, and
whether the destination directory is properly protected.

## 4. IVPN Client service misconfiguration

The service inventory identifies both IVPN Client and NordVPN. The IVPN
Client executable path is shown without quotation marks despite
containing spaces:

`C:\Program Files\IVPN Client\IVPN Service.exe`

The source then examines directory permissions and reports write access
associated with the `scheduler` account.

![IVPN
permissions](https://github.com/user-attachments/assets/10d109ac-e07e-434e-916d-14e170a1d71c)

![NordVPN
permissions](https://github.com/user-attachments/assets/4f20fc80-ebf3-4aa7-b164-921588221560)

A harmless file-copy test is shown, followed by service metadata. The
service is configured for automatic startup and runs as `LocalSystem`.

![Temporary file
test](https://github.com/user-attachments/assets/38fc22a0-ac6f-4d74-a434-ccca35b2ea50)

![Update
test](https://github.com/user-attachments/assets/fcd368b4-1c02-4339-912a-126f965219bd)

The security issue is the combination of an unquoted executable path, a
privileged service identity, and a writable update path that can
influence the service installation directory. An unquoted path
containing spaces can create executable-resolution risks. In a real
environment, quote service paths, remove unnecessary write permissions,
and validate update inputs and destinations.

## 5. Privileged execution and endpoint protection

The source reports that the service/update weakness was used to obtain
`NT AUTHORITY\\SYSTEM`. It then documents attempts to disable Microsoft
Defender and arrange a later task under the `TrustedInstaller` service
identity. Those operational steps are not reproduced.

![Defender configuration
evidence](https://github.com/user-attachments/assets/25e0d58b-d9eb-4069-a087-7bf73c666f7e)

![SYSTEM
context](https://github.com/user-attachments/assets/73967973-f5e7-4ed9-9a19-66861fc0dd2d)

![Scheduled-task
evidence](https://github.com/user-attachments/assets/f9eaba94-f69a-4151-bc50-7d738137542a)

![Restart
evidence](https://github.com/user-attachments/assets/6274cc56-af2f-4b99-a986-81a6b24291c5)

![Defender process
check](https://github.com/user-attachments/assets/c3aba179-dcca-474d-a0dc-13426b87fc16)

The conceptual lesson is that Windows services and scheduled tasks can
run under identities with very different privileges. A task configured
to run as a highly privileged service identity has a much larger
security impact than one running as an ordinary user. Endpoint
protection should remain enabled and its configuration should be
protected against unauthorized changes.

## 6. KeePass discovery and DPAPI dependency

The source says the second flag is on another user's Desktop, but the
pasted text displays its value as `THM{???}`. The value is therefore
unavailable in the source.

The author then finds a KeePass database in the user's Documents
directory and a `ProtectedUserKey.bin` file under the profile. The
KeePass configuration points to the database and indicates that Windows
account protection is enabled.

![Documents
directory](https://github.com/user-attachments/assets/af480758-007b-4175-982c-c281d5b90bc5)

![KeePass
configuration](https://github.com/user-attachments/assets/cb35416b-72d7-4428-b7ec-0ad519c6578f)

Windows DPAPI protects secrets using key material associated with a user
or machine context. As a result, a KeePass-related secret protected
through DPAPI can depend on the original Windows account credentials and
master-key material. The original notes describe cached-credential
manipulation; those credential-extraction and account-modification steps
are omitted. The technical dependency is that an unsupported password
reset can leave DPAPI-protected material inaccessible unless the
corresponding master-key recovery path is handled.

![Credential-related
evidence](https://github.com/user-attachments/assets/07a1b304-0ceb-47f1-9d06-74c5974aa978)

## 7. Why the walkthrough moves from OSIRIS to RA

This is the major transition in the writeup. **OSIRIS and RA are
separate systems in the WindCorp environment.** OSIRIS is the host
investigated in the first part. RA is identified by the author as the
WindCorp domain controller.

The walkthrough moves to RA because the later KeePass/DPAPI recovery
stage depends on domain-level backup-key material. In a domain
environment, DPAPI backup keys provide a recovery mechanism for
protected user data under appropriate conditions. This explains the
change in target: the objective has expanded from local privilege
escalation on OSIRIS to obtaining domain recovery material needed for
the protected user profile.

The source describes domain account changes, privilege changes,
credential extraction, and backup-key export. Those domain-takeover
operations are not reproduced here.

![Domain account
session](https://github.com/user-attachments/assets/e2d0b154-fa99-442c-aa55-ba17baf4ff8d)

![Domain account
activity](https://github.com/user-attachments/assets/19914b71-c32a-439d-aa91-c13332b2c48d)

![Backup-key export
evidence](https://github.com/user-attachments/assets/c7d95ab7-9ab5-4a68-a132-c3c86e899753)

## 8. Recovering the DPAPI-protected KeePass material

After the domain-controller stage, the source returns to the KeePass
user's profile on OSIRIS. It identifies two CQTools utilities:

-   `CQMasterKeyAD.exe`
-   `CQDPAPIBlobSearcher.exe`

The author notes that a 2024 version of CQTools was required. At a high
level, the blob-search utility helps locate DPAPI-protected material,
while the master-key utility works with domain backup-key material to
recover or re-protect a user's DPAPI master key. The exact key
conversion, credential-recovery, and master-key replacement procedure is
omitted.

The source records a discovered master-key file identifier and shows
output indicating that a new master-key file was written.

![DPAPI blob search
result](https://github.com/user-attachments/assets/6548cdec-059f-4843-932a-41c3ed148e6b)

![Master-key processing
output](https://github.com/user-attachments/assets/bdcf91e7-1c3f-4d99-9b84-c6353a494657)

The notes also mention comparing the original and backup file hashes,
restoring hidden/system attributes, and logging off before the final
profile login.

![Logoff
evidence](https://github.com/user-attachments/assets/5f42394f-80f1-4353-ab1b-0b35df7cfc89)

## 9. Final KeePass access

The final stage returns to the Windows profile associated with the
KeePass database. The author reports that an RDP login was needed to
interact with the database. The first KeePass prompt can be misleading:
according to the source, dismissing it allowed the application to use
the profile's stored protection context and open the database interface.

The final flag is in the Bitcoin wallet entry. The author says to edit
the entry and reveal the obscured password field. The pasted source does
not include the flag value, so it cannot be supplied here.

The author also notes that Kali RDP clients did not work reliably in
their environment and that a Windows or FLARE-VM client was a workable
alternative.

## 10. Attack-chain summary

1.  **Initial access on OSIRIS:** validate file transfer and outbound
    connectivity, then establish a remote command session.
2.  **Enumeration:** inspect the account, host configuration, and
    relevant directories.
3.  **Update-script discovery:** identify `copyprofile.cmd` and
    `update.vbs`, plus the associated permissions.
4.  **Service misconfiguration:** identify the IVPN Client unquoted
    service path and the writable update/install path.
5.  **Local privilege escalation:** the source reports obtaining
    `NT AUTHORITY\\SYSTEM` through the service/update weakness.
6.  **KeePass discovery:** find the database and identify its dependency
    on DPAPI-protected profile material.
7.  **Pivot to RA:** access the separate WindCorp domain controller
    because domain DPAPI backup-key material is required for the
    recovery stage.
8.  **DPAPI recovery:** use domain recovery material and CQTools to
    process the user's protected master-key material.
9.  **Final access:** return to the KeePass user's profile, open the
    database, inspect the Bitcoin wallet entry, and reveal the final
    flag.

## 11. Defensive takeaways

-   Quote Windows service executable paths containing spaces.
-   Remove unnecessary write access to application installation
    directories.
-   Treat scheduled update scripts and their source directories as
    privileged code paths.
-   Validate downloaded archives and restrict update destinations.
-   Keep endpoint protection enabled and protect its configuration.
-   Audit scheduled tasks and service identities, especially tasks
    running under highly privileged service accounts.
-   Protect domain DPAPI backup keys as high-value domain secrets.
-   Use approved account-recovery methods rather than unsupported
    password-reset or credential-cache manipulation.
-   Restrict domain-controller administration and monitor unusual
    account, service, scheduled-task, and backup-key activity.

------------------------------------------------------------------------

## Missing values in the source

-   The second flag is shown as `THM{???}`.
-   The final KeePass flag is not printed in the pasted text.

Neither value has been guessed or reconstructed.
