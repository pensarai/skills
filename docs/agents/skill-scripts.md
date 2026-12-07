# Skill scripts

**When this applies:** adding or changing a script under `skills/` that downloads anything when it runs, a command a `SKILL.md` tells an agent to run that installs or downloads something, or a pinned version or hash in either.

## Skill scripts — pinned and checked downloads

Customers install these skills, and an agent that loads one runs its scripts, and the commands its `SKILL.md` gives, on the customer's machine. An install script fetched at runtime runs whatever its host serves that day, so every download is pinned to inputs a diff has to change, and checked before it is used.

- **No `curl | bash`**, in a script or in a command a `SKILL.md` gives (`irm … | iex` included): no download is piped to a shell or an interpreter. Download a pinned release file, check it, then use it, or install through a package manager as below.
- **Scripts that download at runtime pin the version in the URL and check the file with `sha256sum -c` before using it** (`shasum -a 256 -c` where there is no `sha256sum`, as on macOS). A checksum mismatch fails closed when upstream changes the file.
- **Take each hash from the release's published checksums and confirm it by hashing the file yourself.**
- **Bump by hand, the URL and the hash together, in one commit.** No Renovate manager reads a version or hash inside a skill script, so Renovate does not update these.
