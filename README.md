# Task 2: Quarterly User Access Review

**Organization:** Ghatpath Coach Lines Pvt Ltd (Q3 2026-27)  
**Review Date:** Monday, 30 November 2026 (09:00 IST exports)  
**Policy SLA:** Disable leaver/expired contractor accounts within 1 working day; escalate post-exit activity to the security lead today.

| person | system | problem | what to do |
| --- | --- | --- | --- |
| Aarti Deshpande (`GCL-0181`) | directory (`aarti.deshpande`) | Former employee (`status = Left`, exit date `2026-11-14`), account still enabled (`TRUE`), and last logon was `2026-11-21T16:41:07Z` (after exit). | Escalate to the security lead today as possible post-exit activity, disable the account, revoke sessions, and preserve logs. |
| Aarti Deshpande (`GCL-0181`) | vpn (`aarti.deshpande`) | Former employee (`status = Left`, exit date `2026-11-14`), VPN account (`staff`) still enabled (`yes`). | Disable VPN access within 1 working day and review recent session logs alongside the security escalation. |
| Madhuri Gavade (`GCL-0037`) | vpn (`madhuri.gavade`) | Former employee (`status = Left`, exit date `2026-09-30`), privileged VPN account (`admin`) still enabled (`yes`). | Disable VPN account within 1 working day (highest urgency due to `admin` group and longest overdue exit) and audit access logs. |
| Harshad Shaikh (`GCL-0182`) | directory (`harshad.shaikh`) | Former employee (`status = Left`, exit date `16-10-2026`), account still enabled (`TRUE`, last logon `2026-10-16T11:02:41Z`). | Disable account within 1 working day and verify active sessions are terminated. |
| Harshad Shaikh (`GCL-0182`) | vpn (`harshad.shaikh`) | Former employee (`status = Left`, exit date `16-10-2026`), VPN account (`staff`) still enabled (`yes`). | Disable VPN access within 1 working day. |
| Seema Pujari (`CTR-04`) | directory (`ext.seema.pujari`) | Expired contractor (`access_end = 2026-10-31`), account still enabled (`TRUE`, last logon `2026-10-30T09:00:00Z`). | Disable account within 1 working day and notify sponsor `GCL-0154`. |
| Kailas Sawant (`CTR-12`) | vpn (`ext.kailas.sawant`) | Expired contractor (`access_end = 2026-11-15`), VPN account (`vendor`) still enabled (`yes`). | Disable VPN account within 1 working day and notify sponsor `GCL-0188`. |

## Message to IT Team

Hi IT team,

During the Q3 User Access Review (as of 30 November 2026), we found a few leaver and expired-contractor accounts that are still enabled.

The **most urgent** items are:
1. **Aarti Deshpande (`GCL-0181`) — Directory post-exit logon:** Her exit date was 14 November 2026, yet `last_logon_utc` shows `2026-11-21T16:41:07Z`. Please escalate this to the security lead today as a possible incident, preserve logs, and disable both her Directory and VPN accounts.
2. **Madhuri Gavade (`GCL-0037`) — Enabled VPN `admin` account:** She left on 30 September 2026, so her privileged VPN access has been open the longest and carries high blast radius.

After those, please also disable Harshad Shaikh's (`GCL-0182`) Directory/VPN accounts and the expired contractor accounts for Seema Pujari (`CTR-04`) and Kailas Sawant (`CTR-12`), confirming with their sponsors if any renewal is needed. Thanks!
