# THM --- Theseus

## TryHackMe Machine Writeup

**Target:** Theseus\
**Platform:** TryHackMe\
**Primary techniques:** Web enumeration, Server-Side Template Injection
(SSTI), credential discovery, Linux privilege escalation, internal
network enumeration, tunnelling, and file-format analysis.

> **Scope note:** This is a walkthrough of the supplied TryHackMe lab
> notes. The screenshots, observed outputs, discovered credentials, host
> addresses, and flags are retained. Copy-and-paste exploit payloads and
> commands that enable remote code execution, reverse shells, or
> privilege escalation are intentionally not reproduced. Where the
> original notes do not document a transition in enough detail, that gap
> is called out rather than filled with assumptions.

------------------------------------------------------------------------

## 1. Attack-chain overview

The machine is best understood as a sequence of footholds and pivots,
not one continuous shell:

``` text
Attacking machine
      |
      | HTTP enumeration / discover ?key=
      v
Theseus web application
      |
      | SSTI confirmed; application executes as minos
      v
Minos host (initial Linux foothold)
      |
      | Discover entrance credentials
      | Local sudo configuration exposes Nmap as root
      v
Minos host — root
      |
      | Enumerate internal network and establish forwarding
      v
Internal network
      |
      +---- Labyrinth.minos-lxd (10.71.235.159)
      |          |
      |          | SSH with entrance credentials
      |          | CVE-2021-4034 / PwnKit identified
      |          v
      |        Labyrinth — root
      |          |
      |          | Retrieve and inspect ariadne / thread
      |          | Recover image-embedded credentials
      |          v
      |
      +---- Athens.lxd (10.71.235.37)
                 |
                 | SSH as shore with recovered credentials
                 v
              Athens
                 |
                 | Further enumeration (details not present
                 | in the supplied notes)
                 v
             Final flag
```

**Important host distinction:** The web application initially identifies
the executing account as `minos`. The subsequent shell prompt and host
enumeration identify the Linux host as `Minos`. The internal scan then
identifies separate systems named `Labyrinth.minos-lxd`, `Athens.lxd`,
and `Minos.lxd`. The notes do not establish that these labels all refer
to the same network namespace or address, so they are kept distinct
below.

## 2. Initial enumeration

An initial Nmap scan identifies the exposed services and provides the
first view of the target's attack surface.

![Initial Nmap
scan](https://github.com/user-attachments/assets/99d41231-0297-41ce-92fd-d1f803f2669a)

The web service on port 80 presents an unusual string:

![Port 80 landing
page](https://github.com/user-attachments/assets/a6e72953-e8c2-4675-828b-0c4e0561ef9d)

``` text
TGUE?O·S·K·MTUEGI·SYENFE·TOI···SRO·T·SF·OYT···O·T·KUMH·I·AE·NMK··
```

Removing the dot separators gives:

``` text
TGUE?OSKMTUEGISYENFETOISROTSFOYTOTKUMHIAENMK
```

At first glance, this resembles a Scytale cipher. The more useful clue
is the question mark, which suggests that a key or parameter may be
involved.

Parameter discovery with Arjun identifies a parameter named `key`.

![Arjun parameter
discovery](https://github.com/user-attachments/assets/6cc5f9cb-27ce-4209-acc0-93843bb4d032)

The initial cipher-like text is therefore useful as a hint toward the
`key` parameter, rather than necessarily being a standalone cipher
challenge.

## 3. Server-Side Template Injection

With the `key` parameter identified, I tested whether its value was
evaluated by the server-side template engine.

A simple arithmetic expression returned its evaluated result (`49`)
instead of being rendered as literal text. This confirmed Server-Side
Template Injection (SSTI).

The next tests established that the template context exposed Python
application internals. A successful expression returned the identity of
the process:

![SSTI execution
result](https://github.com/user-attachments/assets/18028f4c-cb20-49f2-8bd1-2dc44a75e53a)

``` text
uid=1001(minos) gid=1001(minos) groups=1001(minos)
```

**Finding:** The vulnerable template evaluation runs in the context of
the `minos` operating-system account. The result demonstrates
server-side command execution in the lab environment.

Some early attempts returned an Internal Server Error. The supplied
notes show that a different Python template-object traversal worked. The
precise payload is omitted here, but the screenshot records the
successful result.

## 4. Initial foothold and first flag

Further interaction with the application exposed filesystem information.
The notes record that whitespace in submitted expressions caused HTTP
400 responses, which affected the format of subsequent tests.

The first flag was recovered during this stage.

![First
flag](https://github.com/user-attachments/assets/35026a54-d94d-4cbb-980b-deaa2e1bd330)

**Flag 1**

``` text
THM{499a89a2a064426921732e7d31bc08a}
```

I then enumerated `/home/minos/` and found a file named `Crete_Shores`,
alongside the usual account files and directories.

The file contained another set of credentials:

![Crete Shores
file](https://github.com/user-attachments/assets/f8f5b681-767f-42ce-9f51-c63d039bb2bd)

``` text
Username: entrance
Password: Knossos
```

These credentials become important during the internal-network stage.

## 5. Minos host --- local privilege escalation

The initial foothold is associated with the `minos` account. Local
enumeration identified several installed utilities, including Nmap,
Python, compilers, LXC, and Netcat.

![Local enumeration and SUID
findings](https://github.com/user-attachments/assets/15d46411-fcb9-435e-b2f8-7e22ba3e9840)

The key finding came from reviewing the account's sudo permissions. The
notes show that `minos` could run `/usr/bin/nmap` as root without a
password.

This is a dangerous sudo configuration: Nmap has scripting
functionality, and allowing an unprivileged user to invoke it as root
can provide a path beyond the intended privilege boundary.

![GTFOBins Nmap
reference](https://github.com/user-attachments/assets/3828ce83-a87f-4d6a-88fb-63e3985eb67e)

The lab notes record successful root access through this
misconfiguration. The exact privilege-escalation invocation is
intentionally omitted.

**Result:** Root access was obtained on the Minos host.

### Session stability and direct SSH access

After obtaining root, the existing interactive session became
unreliable. The notes describe generating an SSH key and adding its
public key to root's `authorized_keys`, then reconnecting directly.

![SSH
access](https://github.com/user-attachments/assets/a6a0ad1c-4cdf-453c-b2aa-a6920d6a64ad)

The recorded connection target was:

``` text
root@10.64.159.130
```

This provided a more stable administrative session for continued
enumeration.

## 6. Minos --- internal network discovery

From the root session, I performed another network scan to identify
reachable internal systems.

![Minos and LXD network
view](https://github.com/user-attachments/assets/c2aac07a-f108-4a2a-baca-49633940738a)

![Internal network
scan](https://github.com/user-attachments/assets/8a594e51-6245-44b1-a5e2-193e6bd92b69)

The scan identified the following hosts:

  --------------------------------------------------------------------------
  Host                                         Address Role in the
                                                       investigation
  ----------------------- ---------------------------- ---------------------
  Internal gateway                       `10.71.235.1` Gateway visible from
                                                       the internal
                                                       environment

  `Labyrinth.minos-lxd`                `10.71.235.159` Next SSH foothold

  `Athens.lxd`                          `10.71.235.37` Later SSH target

  `Minos.lxd`                            `10.71.235.7` Additional discovered
                                                       internal host
  --------------------------------------------------------------------------

The important change is that the compromise is no longer limited to the
original web-facing service. The Minos foothold provides visibility into
an internal network containing multiple additional hosts.

## 7. Pivot from Minos to Labyrinth

The credentials recovered from `Crete_Shores` were tested against the
internal Labyrinth host.

The notes record a successful SSH login to:

``` text
entrance@10.71.235.159
```

using the previously discovered `entrance` credentials.

![Successful entrance login to
Labyrinth](https://github.com/user-attachments/assets/0da992d4-f312-4fcb-898a-05311d7ae13e)

This is the first clearly documented host-to-host pivot:

**Minos → Labyrinth**

The transition is credential-based. It is not a second exploitation of
the original SSTI vulnerability.

Once logged into Labyrinth, I began local enumeration.

![Labyrinth
enumeration](https://github.com/user-attachments/assets/3e481a45-f9e7-4cb7-a365-02b8a7df41ca)

## 8. Labyrinth --- PwnKit discovery

The local enumeration results highlighted `pkexec`, leading to
investigation of CVE-2021-4034, commonly known as **PwnKit**.

![PwnKit
finding](https://github.com/user-attachments/assets/4aabc2d3-56f2-4bb7-b9ed-3dc9e7ceefb1)

PwnKit is a local privilege-escalation vulnerability affecting Polkit's
`pkexec` utility. The supplied notes record that the vulnerability was
successfully exercised in the Labyrinth environment and that the session
obtained root privileges.

**Result:** Root access on Labyrinth.

The exact exploit execution is omitted, but the original screenshot and
the recorded result establish the outcome.

## 9. Labyrinth --- flags and additional credentials

After obtaining root on Labyrinth, I continued examining the filesystem.

The first recovered flag was associated with the Minotaur portion of the
challenge.

![Minotaur
flag](https://github.com/user-attachments/assets/6dbcbaf1-8985-4b02-b2de-fb17ad8cb053)

**Flag 2**

``` text
THM{c307b8045208fac06b9faa90e68d2ad4}
```

The next flag was also recovered from the Labyrinth environment.

![Labyrinth
flag](https://github.com/user-attachments/assets/11ff4e78-c4c7-4c2a-a47d-b81d2f3356bc)

**Flag 3**

``` text
THM{6154ea526254375613650183962bf431}
```

Another file contained credentials for an account named `ariadne`:

``` text
Username: ariadne
Password: TheLover
```

The notes record these credentials, but do not show a successful login
using them. They should therefore be treated as discovered credentials,
not as a confirmed host transition.

## 10. Labyrinth --- access to the remaining internal files

The next stage required access to services and files deeper in the
internal environment. I configured port forwarding to make the relevant
internal resources reachable.

![Port
forwarding](https://github.com/user-attachments/assets/a5337c86-896e-4bca-a4c4-23deaec5c4d9)

The notes mention compatibility problems with the tunnelling utilities
initially attempted. An alternative forwarding method was used.

The forwarding session also encountered an interruption:

![Forwarding session
issue](https://github.com/user-attachments/assets/8b41771d-ad7f-4c1b-a9e9-6035fce9da47)

After connectivity was established, I retrieved the remaining files,
including `ariadne` and `thread`.

## 11. File analysis --- `ariadne`

The two files appeared to serve different purposes:

-   `thread` appeared to be a binary exploitation challenge, possibly
    following a ret2win pattern.
-   `ariadne` did not initially open as a normal image and appeared to
    contain malformed or obfuscated JPEG data.

I examined the file for JPEG markers. The notes record two occurrences
of the `FF DB` marker:

``` text
Offset 20: FF DB
Offset 89: FF DB
```

This suggested that the file contained leading data before the image
content. Removing the unnecessary leading bytes and reconstructing the
JPEG structure produced a viewable image.

![Recovered Ariadne
JPEG](https://github.com/user-attachments/assets/3c56f5ec-f556-437a-977e-f15106ad8ea0)

The recovered image revealed another credential pair:

``` text
Username: Shore
Password: KingAegeus
```

This is a separate credential-discovery step. It is not evidence that
the `thread` binary was exploited; the supplied notes do not document a
successful exploit against `thread`.

## 12. Pivot from Labyrinth to Athens

The recovered credentials were then tested against the Athens host
discovered during internal enumeration.

The target was:

``` text
10.71.235.37
```

The first attempts failed because the username's capitalization did not
match the actual account name. Although the image displayed `Shore`, the
working username was lowercase:

``` text
shore
```

Using the recovered password with the lowercase account name produced a
successful SSH login.

![Successful Shore
login](https://github.com/user-attachments/assets/e4a055c0-df19-401b-b7cb-ce8f378132cb)

This is the second clearly documented host-to-host pivot:

**Labyrinth → Athens**

The transition is based on credentials recovered from the reconstructed
`ariadne` image.

A further screenshot records the next stage of the Athens investigation:

![Black
Sails](https://github.com/user-attachments/assets/ab56a5db-edf9-4948-b9a7-1e2a5156c4f7)

The supplied notes do not include the commands or intermediate findings
between the successful Athens login and the final flag. I have left that
portion explicit rather than inventing an undocumented exploitation
path.

## 13. Final flag

The final screenshot records successful completion of the machine.

![Final
flag](https://github.com/user-attachments/assets/77ac59dd-1099-4785-a83b-e8ac9250ae7e)

**Final flag**

``` text
THM{bb2af471e0aea04e982c2e5d0a6fa404}
```

------------------------------------------------------------------------

## 14. Attack path summary

  -----------------------------------------------------------------------
  Stage             Source / foothold Action or finding Result
  ----------------- ----------------- ----------------- -----------------
  1                 Theseus web       Enumerated the    SSTI identified
                    service           `key` parameter   

  2                 Web application   Confirmed         Initial
                                      template          code-execution
                                      evaluation and    foothold
                                      execution as      
                                      `minos`           

  3                 Minos account     Enumerated home   Discovered
                                      directory         `entrance`
                                                        credentials

  4                 Minos account     Identified        Root access on
                                      passwordless sudo Minos
                                      permission for    
                                      Nmap              

  5                 Minos root        Enumerated        Discovered
                    session           internal network  Labyrinth and
                                                        Athens

  6                 Minos → Labyrinth Authenticated     Shell on
                                      with `entrance`   Labyrinth
                                      credentials       

  7                 Labyrinth         Identified        Root access on
                                      CVE-2021-4034 /   Labyrinth
                                      PwnKit            

  8                 Labyrinth root    Retrieved and     Reconstructed
                                      inspected         `ariadne` image
                                      challenge files   

  9                 Labyrinth →       Used credentials  SSH access as
                    Athens            recovered from    `shore`
                                      the image         

  10                Athens            Continued         Final flag
                                      investigation     recovered
  -----------------------------------------------------------------------

## 15. Key takeaways

This machine combined several different techniques into a multi-host
attack chain:

1.  **Web enumeration:** Identifying an undocumented application
    parameter.
2.  **SSTI:** Recognizing that user-controlled input was evaluated by a
    server-side template engine.
3.  **Credential discovery:** Finding reusable credentials in a user's
    home directory.
4.  **Sudo misconfiguration:** Identifying an overly permissive Nmap
    sudo rule.
5.  **Internal network enumeration:** Discovering additional hosts
    beyond the initial web application.
6.  **Credential-based pivoting:** Reusing discovered credentials to
    access Labyrinth.
7.  **Local privilege escalation:** Identifying the PwnKit vulnerability
    on Labyrinth.
8.  **File-format analysis:** Recovering a JPEG from a malformed file.
9.  **Credential recovery:** Extracting the next account credentials
    from the reconstructed image.
10. **Further lateral movement:** Using those credentials to access
    Athens.

The most interesting part of Theseus was the way the initial web
vulnerability opened the door to a much larger environment. Each stage
exposed information needed for the next, and the challenge shifted from
web exploitation to Linux enumeration, internal network access, and file
analysis.

The `ariadne` image was a particularly memorable part of the machine.
What first looked like a broken file turned out to contain the
credentials needed for the next host.

**Machine completed.**
