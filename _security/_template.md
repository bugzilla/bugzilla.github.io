---
title: "x.x.x, y.y.y, and z.z.z Security Advisory" # affected supported-release versions only, no development versions
versions: ["x.x.x+1", "y.y.y+1", "z.z.z+1"] # fixed versions, ascending
date: yyyy-mm-dd
bugs:
- summary: |-
    A short summary
  class: Type of a security vulnerability
  severity: Medium
  # cvss4: # Optional CVSS 4.0 base scores; each requires its vector
  #   - score: 8.7
  #     vector: "CVSS:4.0/AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:N/VA:N/SC:N/SI:N/SA:N"
  #     label: Affected version or component # Optional
  cwe: "CWE-xxx: Human-readable CWE name"
  affected: Bugzilla x.x.x, y.y.y and zzz
  fixed-in: x.x.x+1, y.y.y+1 and zzz+1
  description: |-
    A long description
  references: # any number of url or text references
    - url: https://bugzilla.mozilla.org/show_bug.cgi?id=xxx
      label: Bug xxx # optional, the url will be used as the label if not provided
    - text: Fixed upstream in Email-Sender 2.601 # a plain text reference.
  cve: # CVE-yyyy-xxxx
  reported-by: # Reporter
  fixed-by: # Fixer
---
