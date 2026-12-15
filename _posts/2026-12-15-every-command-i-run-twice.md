---
layout: post
title:  "Every Command I Run Twice: A Supply Chain for One Person"
date:   2026-12-15 00:30:00 -0000
categories: linux dotfiles nix
---

The AUR is the best thing about Arch Linux and also the reason my machines
don't use it. Anyone can publish a PKGBUILD, a PKGBUILD is an arbitrary
shell script that runs as root, and "somebody probably looked at it" is
not a security model. It is a fantastic community effort. It is not
something I want executing as root on the machines that hold my life.

So a while ago I removed the AUR from my machines entirely and replaced
it with a ladder. Every package I install comes from the first tier that
can provide it, and every tier has a reason:

1. **pacman.** Arch's official repos, GPG-signed. Most things live here
   and that is the end of the story.
2. **Upstream release assets.** The project's own binaries or tarballs
   from its own release page -- sha256-checked against the project's own
   checksum file, and GPG-verified where the project signs releases
   (Mullvad Browser, LibreWolf, HandBrake all do this properly).
3. **nix.** A local flake wrapping nixpkgs, pinned by a committed lock.
   Hermetic builds, a binary cache, and PRs I didn't have to write.
4. **From source.** Pinned as git submodules, pointer-committed the same
   way the flake lock is, so builds are reproducible too.
5. **flatpak.** The escape hatch, for the handful of things that only
   ship that way.

No AUR, no yay, no helper that pipelines strangers' scripts into a root
shell. If a package isn't in the official repos, it comes from the people
who wrote it, with their signature on it, or it gets built from source
with the commit hash recorded.

## The other half: every command I run twice

The package ladder is only half of it. The rule that actually changed
how I use my machines: **if I ran a one-off command to fix something,
I've introduced a bug.** The next machine won't have that fix. Nothing
about "I'll remember to do that again" has ever survived contact with a
fresh install.

So every state change -- installing a package, deploying a config,
enabling a service, building a cache -- is a numbered migration in one
repo, written to be idempotent, safe to re-run, and non-fatal when one
step fails. There are 150+ of them now. A fresh Arch install converges
into my workstation with one command, and the same migrations converge
an x86_64 desktop and an ARM Raspberry Pi.

The discipline pays off in concrete ways. Example: the Arch `nix` package
links mimalloc and segfaults on glibc ABI bumps -- a known, annoying trap.
My migrations install nix from upstream releases instead, so that bug
simply never happens on my machines, including the ones that don't exist
yet.

## Is this overkill?

For a fleet of company machines, this is Tuesday. For one person's
laptops, it is a hobby that behaves like a job -- which is exactly the
fun part. The payoff is boring in the best way: nothing on my machines
has an unverified origin, nothing is configured by hand, and "how does
the next machine get this?" always has an answer.

Repo: [github.com/funkybooboo/dotfiles](https://github.com/funkybooboo/dotfiles)
