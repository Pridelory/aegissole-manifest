# AegisSole Signed Server-List Manifest (Mirror)

Backup mirror for the AegisSole client offline-fallback path. The latest
signed manifest is always at the `manifest-latest` release tag:

> https://github.com/Pridelory/aegissole-manifest/releases/download/manifest-latest/servers.v1.signed

Primary mirror is Cloudflare R2 at `https://static.aegoralab.com/servers.v1.signed`.
Clients try R2 first, fall through to this repo on failure.

The signed envelope schema, canonical signing string, and client-side
verification rules are in `controlplane/docs/MANIFEST_SCHEMA.md` of the
main project. This repo only carries the release assets — no source.

Publisher: `infra/scripts/publish-manifest.sh`. Signed with ed25519;
public key is hardcoded into the four client apps.

Do NOT manually upload manifests here — only the publisher script
should touch this repo. Manual uploads will be overwritten on next
publish.
