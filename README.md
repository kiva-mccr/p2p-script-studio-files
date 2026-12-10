# P2P Script Studio: files site

The big files of [P2P Script Studio](https://github.com/kiva-mccr/p2p-script-studio), served at
https://p2p-files.kivamccr.xyz/: the speech models (pinned in the app's `src/lib/models.lock.json`) and the big
example (its newest `big-example-…` release).

They live on a site of their own (the app's BX-9) so the app's deploy carries only the app, a few MB, instead of
420 MB every merge. This repo holds only the workflow: `Publish` checks out the app's repo and runs its
`scripts/filesite.ts` steps (read `scripts/filesite.md` there). It runs every hour, and builds and publishes only when
the pins or the newest big example changed. Run it by hand from Actions › Publish › Run workflow.

Every file published is listed with its SHA-256 in `sha256sums.txt`, signed by a build attestation.
