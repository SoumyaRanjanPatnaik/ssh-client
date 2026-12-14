<!-- SPDX-License-Identifier: GPL-3.0-only -->
<!-- Copyright 2026 Canonical Ltd. -->

# SSH SDK for Workshop

Connect from a workshop to SSH servers, including Git remotes. The SDK
installs the OpenSSH client and preserves verified server host keys across
refreshes. You can use a workshop-specific key or connect your host's SSH
agent when you want to use keys it holds.

## Quickstart

Run `sdkcraft try` from the `ssh-client` SDK source directory. Use the resulting
SDK in an Ubuntu 24.04 amd64 LXD container workshop:

```yaml
name: ssh-dev
base: ubuntu@24.04
sdks:
  - name: try-ssh-client
```

Run `workshop launch` (or `workshop refresh` for an existing workshop) from
your project, then check `workshop exec -- ssh -V`. To use Git over SSH, add
[git-latest](https://github.com/SoumyaRanjanPatnaik/git-latest) or use Git already in the workshop.

## Use a workshop-specific key

Generate a key inside the workshop and authorize its **public** key on the
server or Git forge:

```bash
workshop exec -- bash -lc 'ssh-keygen -t ed25519 -f ~/.ssh/id_workshop'
workshop exec -- bash -lc 'cat ~/.ssh/id_workshop.pub'
workshop exec -- bash -lc 'ssh -o IdentitiesOnly=yes -i ~/.ssh/id_workshop user@example.com'
```

To use the same key for Git remotes, set `IdentityFile` and `IdentitiesOnly`
in `~/.ssh/config` inside the workshop. Private keys and `~/.ssh/config` are
not saved by the SDK. If you need a key to survive a rebuilding refresh,
store it in a deliberately configured persistent location outside the
shared project checkout.

## Forward the host agent (optional)

Check `ssh-add -l` on the host first. Then connect the optional `ssh-agent`
plug and verify that the same key is available in the workshop:

```bash
workshop connect ssh-dev/ssh-client:ssh-agent
workshop exec -- ssh-add -l
```

Replace `ssh-dev` with your workshop name. If the workshop can't see the
host's keys, check `workshop connections --all`. If your SSH agent is set
only in your shell, run `systemctl --user import-environment SSH_AUTH_SOCK`
from the host shell where `ssh-add -l` works, then reconnect.

When the agent has several keys, set `IdentitiesOnly yes` and point
`IdentityFile` at the matching **public** key in the workshop's `~/.ssh/config`.
OpenSSH will use the agent to prove possession of the private key.

While connected, any process in the workshop can request authentication
from the host agent. Disconnect it with `workshop disconnect ssh-dev/ssh-client:ssh-agent`
when you no longer need it.

## Verify server host keys

On first contact, compare the fingerprint OpenSSH prints with one published
by your server operator before accepting it. The SDK preserves
`~/.ssh/known_hosts` across rebuilding refreshes. If a previously trusted
server presents a different key, verify the rotation before updating trust.

## License

The SDK source is licensed under [GPL-3.0-only](COPYING).
