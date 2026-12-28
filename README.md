# EdVyro Task 3: Local Reconnaissance and Attack Surface Map

Ethical Hacking internship, Harsh Zagade. Prepared 28 December 2026.
This folder is the one-link submission for the task.

## What I did

Part A: I mapped my authorised lab target, the Vidyanta Notice Board
practice target at `http://127.0.0.1:4871`, running only on my own
computer. I checked isolation first, then worked as a stranger and as
each lab account (faculty and two students), then read the source code
and marked which routes only the source revealed. Every command in the
log targets 127.0.0.1 only. Risky routes were mapped, not exploited;
testing them is the next task.

Part B: I analysed the recorded VidyaLab scan against its written
authorization and asset register. The scan command used a wider range
than authorized, so the one out-of-range host is excluded and not
analysed. I did not probe any VidyaLab address.

## Files

- `recon-workbook.xlsx` - command log (44 entries), services, routes
  and inputs (17 routes: 9 found by browsing, 8 only in source),
  headers and cookies, 14 hypotheses with priorities, and the
  VidyaLab lab-network sheet.
- `attack-surface.svg` and `attack-surface.png` - diagram of entry
  points grouped by who can reach them, with hypothesis IDs.
- `recon-summary.pdf` - two to three page summary: scope, counts,
  diagram, top hypotheses, black-box versus source, and Part B.
- `evidence/` - redacted raw outputs the command log points to
  (`recon-001.txt` to `recon-044.txt`). Cookie values are cut to
  first/last four characters; no lab passwords are included.
- `services.csv` - Part B open ports from `scripts/parse_scan.py`,
  in-scope rows only (31 rows); the out-of-range host was removed.

## Honest notes

- Service and version were checked with `ss`, `curl`, a python socket
  and `nmap -sT -sV -p 4871 127.0.0.1` (evidence/recon-044.txt).
  TCP connect scan was used because raw sockets are not permitted in
  the virtual machine used. One port, loopback only.
- The isolation script passed the loopback check and `ss` showed the
  target listening on 127.0.0.1 only, but one of the VM's own
  interface addresses also answered the script's probe, so the script
  reported 1 failed check. This is recorded in the workbook and
  summary instead of being hidden.
- All people, accounts and data in the lab are fictional.

## EdVyro deliverables

1. Network map: `attack-surface.png` and `attack-surface.svg`.
2. Service inventory: `services.csv` and the workbook Services sheet.
3. Risk register: workbook Hypotheses sheet, 14 prioritised hypotheses.
4. Next-test plan: workbook Hypotheses sheet Safe test column and the
   prioritised safe tests in `recon-summary.pdf`.

## Checklist proof

1. Target recorded and inside isolated lab: recon-summary.pdf scope
   section and workbook Command log rows 1 to 3. The target binds
   127.0.0.1 only (ss proof in evidence). No non-loopback target was
   contacted in Part A. Part B is a recorded scan file, not probing.
2. Services, versions, routes, headers, inputs enumerated: workbook
   Services, Routes and inputs, and Headers and cookies sheets.
3. Each observation mapped to a risk hypothesis: workbook Hypotheses
   sheet (14) and Lab network sheet. The session secret finding is
   named only; the secret value is not included anywhere.
4. One public or view-only link: this folder, with workbook, summary
   PDF, diagram, evidence/ and services.csv together.

Part B count note: 2 Exclude rows in the workbook are 1 out-of-range
host with 2 open ports. Both are excluded; services.csv has the 31
in-scope rows only.
