# Wazuh Security Writeups

Lab write-ups on detection engineering and security monitoring with Wazuh, published independently and as part of the Wazuh Ambassadors Program. Each entry states the environment, the commands used, the evidence collected and what was not tested.

Full articles live on [edisonbujupi.vercel.app](https://edisonbujupi.vercel.app/research/) and [Medium](https://medium.com/@ebujupi17). This repo indexes them and holds the reproducible lab artifacts — rules, scripts, configs — behind each one.

## Write-ups

| Title | Covers | Site | Medium |
|---|---|---|---|
| Beyond SSH: Catching Web Login Brute Force with Wazuh in a DVWA Lab | Custom correlation rule (100710/100711), MITRE T1110 mapping, DVWA as the attack target | [Read](https://edisonbujupi.vercel.app/research/dvwa-brute-force-detection/) | [Read](https://medium.com/@ebujupi17) |

## Lab artifacts

Rule files, scripts and configs for each write-up, organized by entry.

```
/dvwa-brute-force-detection/
  local_rules.xml     — rules 100710, 100711
  test-login.ps1       — PowerShell brute-force test script
```

## Independence

Published as part of the Wazuh Ambassadors Program where noted. This repository is owned and maintained independently and is not operated or endorsed by Wazuh. Wazuh is a trademark of its owner.

## Links

- [Research site](https://edisonbujupi.vercel.app/)
- [Medium](https://medium.com/@ebujupi17)
- [LinkedIn](https://www.linkedin.com/in/edison-bujupi-0a3924292/)
- [Wazuh Ambassadors Program](https://wazuh.com/ambassadors-program/?utm_source=ambassadors&utm_medium=referral&utm_campaign=ambassadors+program)