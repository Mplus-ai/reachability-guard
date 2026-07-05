# Reachability Guard — access & downloads

Invite-only preview of **Reachability Guard**: it finds the cloud access paths
that shouldn't exist — the ones that only emerge when individually-correct
Terraform, IAM & Kubernetes rules combine (the Capital-One class of breach that
single-file scanners miss).

**→ Download & setup instructions: https://mplus-ai.github.io/reachability-guard/**

## Access is gated

The tool requires a per-tester access key to run and won't work without one.
Request a key (see the page above). Your key identifies you and expires.

## Privacy

The binary only **parses** your files locally. It never runs Terraform, never
contacts a cloud account, and uploads nothing — your infrastructure config
never leaves your machine.

_This repository contains distribution files and documentation only — not the
source code._
