---
description: Fix hourly reports that show no honey, missing interactive reports and stream links that don't work.
---

# Report and stream problems

## The hourly report shows 0 honey earned

The report shows `Honey Earned: 0` next to a huge **Hourly Average**. On 1.4.0, one bad honey reading could zero the whole hour. Update to 1.4.1a or later. See [Updates and betas](../using-the-macro/updates.md).

## There's no interactive report

Interactive reports, including the ones in [Fuzzy Remote](../remote/using-the-dashboard.md), need 1.4.1d or later. A new session says "No report data yet" until it has a few minutes of samples.

## "No active stream URL found"

Turn the stream on, start the macro, wait about 15 seconds and run `/streamurl` again. If it still fails, check that cloudflared is installed. See [Stream setup](../discord-setup/stream-setup.md).
