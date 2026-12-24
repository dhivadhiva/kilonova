# Snap Store manual review request: kilonova

Revision 3 (0.4.0) sits in "Manual review pending". New crypto-wallet snaps
always go to human review, and the snap's visibility cannot be switched from
Private to Public until a reviewer approves it.

Post the text below as feedback on the revision page:
https://dashboard.snapcraft.io/snaps/kilonova/revisions/3/
("Add feedback for this revision"). If nothing moves within a few days, post
the same text as a new topic in the store-requests category of
https://forum.snapcraft.io.

---

Hello, and thanks for reviewing.

Kilonova is an open-source Monero wallet that Dhiva Labs develops and
publishes. This store account (Dhiva-Labs / dhivakar1010) is the project's
publisher.

- Source (MIT): https://github.com/Dhiva-Labs/kilonova
- This revision is the v0.4.0 release:
  https://github.com/Dhiva-Labs/kilonova/releases/tag/v0.4.0
  The snap repackages that release's linux-x64 tarball, whose SHA-256 is
  listed in the release's SHA256SUMS.
- Privacy policy: https://github.com/Dhiva-Labs/kilonova/blob/main/PRIVACY.md

It is an original wallet. It does not use or imitate the name, branding or
look of any other wallet or exchange. It never asks for seeds or keys to be
sent anywhere. Keys and wallet files are created locally, encrypted with the
user's password, and kept in the snap's user data folder. The app talks only
to the Monero node or light-wallet server that the user picks.

Confinement is strict, using only the gnome extension's desktop plugs plus
`network`.

The same build is distributed on GitHub, and Flatpak and F-Droid recipes for
it are on the way. Please tell me if you need anything else to verify the
publisher.
