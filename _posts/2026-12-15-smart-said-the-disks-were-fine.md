---
layout: post
title:  "SMART Said the Disks Were Fine, and the NAS Was Dying Anyway"
date:   2026-12-15 00:05:00 -0000
categories: homelab proxmox storage
---

For about a month, my five-node Proxmox cluster felt wrong in ways I
could not name. A few containers doing parallel package installs over
the NFS share could stall a whole host: load climbing past 28 with
completely idle CPUs, the filesystem's journal threads stuck in
uninterruptible sleep, I/O pressure at 95 percent, and the share itself
flapping between active and inactive. `pvesh` calls that should take
milliseconds took five seconds. Everyone's first suspect, including mine,
was the network. It wasn't the network.

On 2026-11-30 I found the real cause: the NAS pool's drives were SMR.

## Shingled, and quietly wrong for the job

The pool is two Seagate ST4000DM004s in a ZFS mirror. Four-terabyte
"desktop" drives that, it turns out, are shingled magnetic recording:
tracks overlap like roof shingles, so a random write sometimes means
rewriting the whole stripe underneath it. Under the fleet's live load,
about 33 random writes per second, the drives collapse into
shingle-rewrite stalls: 97 percent disk busy while completing about six
writes per second, write latency past 500ms, the NAS at 74 percent I/O
pressure. Reads never suffered -- 23ms, same as always -- which is
exactly why the problem hid for weeks. Media streaming was flawless.
Only writes melted, and my fleet's writes are mostly small and random:
container root filesystems, package databases, config churn.

And SMART was clean the entire time. Every attribute, every drive, all
month. The drives were not failing. They were doing exactly what SMR
does, on a workload SMR was never meant to serve.

## The fix, and what the fix broke

The interim move was blunt and effective: every container root
filesystem moved off the NAS onto node-local SSD. Package installs now
run at local-SSD speed, and the NAS keeps the workloads SMR handles
well: nightly vzdump archives, media, templates, the B2 sync. A proper
two-tier NAS split is the long-term plan and under research.

But the fix quietly killed a recovery recipe I was proud of. When a
node's USB NIC died earlier in the year, the recipe was simple: with
guest root filesystems on shared storage, you relocate a guest by
moving its config file in Proxmox's pmxcfs to a surviving node and
starting it there. Two commands, no data motion. That recipe only
worked *because* root filesystems were shared. They aren't anymore --
so today an offline node means a vzdump restore to a survivor, the
manifest's placement field has to be updated or the next converge
fights you, and my two-command trick is retired.

Which is the second lesson, maybe the better one: **every architecture
change silently rewrites your recovery runbook.** The fix and the
runbook lived in different notes, and the runbook rotted the moment the
fix landed. They live together now.

## What I keep from it

- "Healthy by every metric" can still be the wrong hardware for the
  workload. Consumer drive labels won't tell you the recording
  technology; the model number will.
- When reads are fast but writes melt, think recording technology
  before you blame the network.
- Recovery docs are coupled to architecture. Change one, re-derive the
  other, or the next outage gets debugged against a runbook that no
  longer exists.

The whole cluster -- five nodes, ~35 services, the NAS, the router --
converges from one repo:
[github.com/funkybooboo/homelab](https://github.com/funkybooboo/homelab).
