# Unattended Remote Access Software: What It Really Costs Per Machine, Which Licensing Model Fits Your Fleet, and Where Unattended Access Fails on a Mac (RemotePC Plans Compared)

Unattended remote access software is sold in four incompatible ways, and the licensing model a vendor picks moves your annual bill further than any feature difference on the box. MSP360 Connect Pro charges **$89.99 per year for each device you connect from**. SimpleHelp licenses by concurrent session and its Standard tier already covers up to 1,000 remote machines. Splashtop's remote access side counts named users. RemotePC counts the computers you want to reach, which is the model most buyers assume is universal and which almost no vendor actually uses.

If you're responsible for a fixed set of office PCs, a server and a couple of Macs, per-computer pricing is the easiest to budget for. RemotePC's plan cards list always-on access and PC/Mac/Linux coverage as standard, with unlimited concurrent sessions rather than a session cap.

👉 [See RemotePC's current plans and per-computer pricing](https://app.remotepc.com/rpcnew/signup/pref/cash20)

> **The short version**
> One technician reaching a couple of dozen Windows machines: a smaller RemotePC per-computer tier is the least fiddly option, and the one-year term is the sensible starting point.
> Three or more technicians sharing a larger fleet: work through the four licensing models below against your own headcount before you pay for anything.
> Mac-heavy fleet: get written confirmation that unattended access works on the Mac host, not just that the product "supports Mac".

## RemotePC's plans, as they appear on the pricing page

RemotePC sells subscriptions sized to the number of computers you need to reach, and the FAQ says you can upgrade to a different plan whenever your machine count changes. Two multi-user tiers sit above those subscriptions.

| Plan | What it covers | Unattended access and admin features | Price | Get it |
| --- | --- | --- | --- | --- |
| Per-computer subscriptions | Sized to how many computers you need to reach | Always-ON access, unlimited concurrent sessions, PC/Mac/Linux, file transfer, remote reboot, session recording, remote printing, web access, RDP Connector | Varies with machine count; the plan card shows the figure for your fleet | [Check the per-computer pricing](https://app.remotepc.com/rpcnew/signup/pref/cash20) |
| Team | Multi-user account with user management | The always-on core plus adding and organising users, endpoint cloud backup, Active Directory/SSO, directory sync, on-demand HelpDesk | Shown on the Team plan card | [View the Team plan](https://app.remotepc.com/rpcnew/signup/pref/cash20) |
| Enterprise | 100 remote computers from a single account | Everything above plus scheduled access windows, computer grouping, remote deployment, and per-user roles and access permissions | **$56,990.00 list, $42,742.50 for two years** | [View the Enterprise plan](https://app.remotepc.com/rpcnew/signup/pref/cash20) |

Two things worth reading off that table. The Enterprise figure is the only price displayed directly on the public page, and at roughly $21,000 a year it is not a small-business decision; it exists for organisations that need deployment, grouping and role separation across 100 machines. The jump from Team to Enterprise is almost entirely about control rather than connectivity: scheduled access windows, computer grouping, remote deployment and role-based permissions appear in the Enterprise feature list and not in the Team one. If you have five technicians and 40 machines, you're paying for features you may never switch on.

I'm not going to quote a number for the per-computer tiers. Those prices track your machine count, so the only accurate figure is the one on the plan card for your fleet size, and the page is the place to read it.

## What "unattended" actually means, and what replaces the PIN

Unattended remote access means an authorised user connects to a remote computer without another person having to approve the connection each time. It's the difference between helping a colleague who's sitting at their desk and patching a machine in an empty office at 11pm.

The authentication method is where products diverge. MSP360 Connect Pro replaces the rotating PIN with authorised Windows credentials, plus an optional custom password if you configure one. AnyDesk asks you to set a strong password in the remote device's security settings, and with automatic login enabled, later connections start without re-entering it. SimpleHelp installs a Remote Access Service that registers the machine with your server so it stays available in the Technician Console. SetMe generates a lightweight installer from its portal and the machine stays reachable afterwards.

None of these require someone to click "accept" at the far end, though several let you require that consent anyway if privacy policy demands it.

## The four licensing models, and what each does to your bill

This is the part that decides whether you're paying $270 or $2,000 a year for the same 60 machines.

| Licensing model | Verified example | How the bill scales |
| --- | --- | --- |
| Per device you connect *from* | MSP360 Connect Pro, **$89.99/year per device used to initiate connections** | One technician on one laptop pays $89.99 regardless of how many remote machines they reach, but the address book holds 25 saved devices |
| Per seat, unlimited remote machines | SetMe Professional, one seat manages an unlimited number of unattended computers (Solo caps at 200) | Three technicians, 200 machines: three seats |
| Per concurrent session | SimpleHelp, licensed by concurrent sessions; Standard includes up to 1,000 Remote Access machines | Cost follows how many sessions run at once, not how many machines exist |
| Per named user | Splashtop Enterprise, remote access licensed per named user, remote support per concurrent technician | Every employee who needs their own work PC adds a licence |
| Per remote computer | RemotePC, subscriptions sized to computer count; Enterprise = 100 computers from one account | Cost tracks the size of the fleet, not the size of the IT team |

The MSP360 number is the one most often misread. It's per *initiating* device, so a solo admin supporting 60 Windows servers still pays $89.99 a year, which makes it one of the cheapest legitimate options at that scale. The catch is the 25-device address book and the platform limit covered below.

For a team of three supporting 60 machines, SetMe's single-seat-unlimited-machines model and SimpleHelp's concurrent-session model both decouple cost from fleet size, while RemotePC and Splashtop scale with machines and users respectively. Run your own numbers on those two axes before you compare sticker prices.

## Three things that decide the purchase, and rarely appear on the comparison table

**Unattended access on a Mac is a separate question from Mac support.** MSP360 states plainly that Connect supports remote access to macOS computers but unattended access currently works only when the remote host is Windows; connections to a remote Mac are attended. SimpleHelp does provide a macOS Remote Access Service, with the caveat that macOS and Linux Wayland desktops need operating system permissions for screen capture and control. SetMe's unattended agent installs on remote Windows and macOS computers only, with no Linux agent. RemotePC lists PC, Mac and Linux coverage and always-on access, and its Mac client includes a restart-with-FileVault-password option, which is the specific capability you need when rebooting a headless Mac. That last detail is worth more than any "supports Mac" badge, because a remote Mac you can't reboot after a FileVault prompt is a remote Mac you'll drive to.

**Servers deserve their own confirmation.** MSP360 explicitly supports unattended access to Windows Server systems, which is not something every vendor's FAQ bothers to say. RemotePC's Enterprise tier covers 100 remote computers from one account, and its feature list includes RDP Connector and remote reboot. If you're buying mainly to maintain servers rather than desktops, ask the server question directly instead of inferring it from a desktop feature list.

**Audit trails and permission scoping cost extra, and compliance teams ask for them.** SimpleHelp logs every connection in History, lets you restrict a technician account to a single machine group, and can enforce multi-factor authentication. Splashtop Enterprise logs connections, file transfers and management events, supports SSO/SAML and SCIM provisioning through Azure AD, and offers granular role-based permissions, with some network-level controls available only on request through sales. On RemotePC's side, per-user roles and access permissions appear at the Enterprise tier. If your auditor wants to know who connected to which machine and when, that capability sits in the upper tiers at every vendor here.

## When the expensive tier is the wrong purchase

Buy up only when a specific requirement forces it.

- **One or two technicians, Windows machines only, no compliance requirement.** A smaller RemotePC tier or MSP360 at $89.99 per initiating device covers you. Session recording, deployment and role separation won't earn back their cost.
- **You need to reach Macs unattended.** Check the host-side support first; MSP360 rules it out for Mac hosts entirely, and the others attach OS permission requirements.
- **You need scheduled access windows or per-technician machine scoping.** That's where Team-level plans stop and Enterprise-level plans begin, at RemotePC and elsewhere.
- **You support a large fleet with a small team.** Per-computer pricing punishes you for fleet size. SetMe's unlimited-machines-per-seat model and SimpleHelp's concurrent-session model are built for that shape.
- **You want to test before committing.** SimpleHelp offers every feature free for 30 days, and SetMe's trial requires no credit card. Use one of those to rehearse your actual workflow, including a connection when nobody is logged in, before you sign an annual term anywhere.

## FAQ

**Does someone need to be at the remote computer to connect?**
No. Once the service or agent is installed and the machine is online, an authorised technician connects without anyone present. Several products let you require a logged-in user's consent before the session starts, if your policy needs it.

**Can it reconnect after a reboot?**
SetMe lets you sign in after a reboot using saved credentials. RemotePC's Mac client can restart the system with the FileVault password. For anything else, confirm the behaviour with the vendor, since it depends on whether the machine auto-logs-in after restarting.

**Am I charged per computer or per person?**
Depends entirely on the vendor, and this is the single biggest source of bill shock. MSP360 charges per initiating device, SimpleHelp per concurrent session, Splashtop per named user for remote access, SetMe per seat with unlimited machines, and RemotePC per computer.

**Can I use unattended access on a Mac?**
Sometimes. MSP360 supports it only on Windows hosts. SimpleHelp supports macOS hosts subject to granting screen capture and control permissions. SetMe installs its unattended agent on Windows and macOS. Ask specifically about the host side before paying.

**Is there a free trial?**
SimpleHelp gives you 30 days with every feature, and SetMe's trial needs no credit card. Check the current terms on RemotePC's own pages rather than assuming a trial length.

## Picking your plan

Match the plan to the constraint that actually binds you. If your constraint is the number of computers you maintain, RemotePC's per-computer structure maps cleanly onto it, with always-on access and unlimited concurrent sessions from the entry tiers upward. If your constraint is headcount, a seat-based or session-based model will beat it on price. If your constraint is a Mac host or an audit requirement, that narrows the field before price enters the conversation.

Two things to confirm before you enter a card number: whether unattended access is supported on the specific operating systems at the remote end, and what the renewal price is after any introductory term expires. Both are cheaper to check now than to discover at renewal.

👉 [Start with RemotePC's plan comparison and pick the tier that matches your machine count](https://app.remotepc.com/rpcnew/signup/pref/cash20)
