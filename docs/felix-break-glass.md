# Break-glass runbook for Felix

If Steffen is unavailable and you need to administer the family network or run backups on `opus`, start here. Last updated 2026-12-30.

## What you already have

- You are an **Admin** of the `uhlig-it` Tailscale tailnet as `fpuhlig@github`. Sign in at <https://login.tailscale.com/admin> with your GitHub account. Tailscale defines Admin as able to perform any action in the admin console, including modifying the tailnet policy file, managing users and devices, creating auth keys and API tokens, managing DNS and services, sharing nodes, and changing billing. See [User roles](https://tailscale.com/kb/1138/user-roles).
- `opus` is shared with you in your own tailnet. From your MacBook: `ssh fpuhlig@opus`. The `fpuhlig` OS account has `sudo` and `docker`, so you can run the opus backups and administer that host. See [`fpuhlig-opus-first-connection.md`](fpuhlig-opus-first-connection.md).
- The Tailscale SSH policy admits `fpuhlig@github` as the OS account `fpuhlig` on `tag:shared-felix` only, and that tag is on `opus`. The old `autogroup:admin` SSH grant was removed on 2026-12-30, so being a tailnet Admin no longer automatically grants SSH to other hosts.
- Steffen (`suhlig@github`) is the **Owner**. Tailscale allows only one Owner, and its documentation says ownership cannot be changed on a tailnet that uses a shared login domain such as `@github`; treat Owner-only actions as needing Steffen or Tailscale support. You can still administer the network as Admin.

## Emergency access to the servers

Use `opus` as the jump host. An existing server-to-server SSH rule admits `root` from one `tag:server` host to another, so this does not require a policy change:

1. On your MacBook, run `ssh fpuhlig@opus`.
2. On `opus`, run `sudo tailscale ssh root@neon` (also `soda`, `shop`, or `pi5`). This gives you `root` on the target; use `su - suhlig` (or `su - aishe` on `neon`) for normal administration.
3. From `root` on the target you can inspect services and logs, and run `systemctl`, `docker`, and filesystem work.

This path also means “only on opus” is a normal-operations rule, not a hard security boundary: anyone with `sudo` on any `tag:server` host can hop to the other servers as `root`.

Limitations:

- `tag:appliance` hosts (`pascal`, `hansahaus`, `fortcarsta`, `wordclock`, `ha-kiosk`, `thermoking`) keep `RunSSH=false` and use key-based SSH, so Tailscale SSH does not reach them. They are outside this hop; use existing keys/Ansible or ask Steffen.
- If you need a network path from your own MacBook to family nodes rather than from `opus`, generate an auth key in the admin console under Settings → Keys and add a device to the `uhlig-it` tailnet, then use normal `ssh` or `tailscale ssh` from that device.

## If you need to change the Tailscale policy

The source of truth is [`playbooks/fleet/files/tailscale-policy.hujson`](../playbooks/fleet/files/tailscale-policy.hujson) in `uhlig-it/infrastructure`, applied with `ansible-playbook playbooks/fleet/tailscale_policy.yml`. Manual admin-console edits are overwritten the next time that playbook runs.

For a temporary emergency change, edit the policy in the admin console at <https://login.tailscale.com/admin/acls>. For example, to admit your login as the existing `suhlig` admin account on all servers, add or extend an `ssh` rule:

```json
{
  "action": "accept",
  "src":    ["fpuhlig@github"],
  "dst":    ["tag:server"],
  "users":  ["suhlig"]
}
```

Include `aishe` in `users` if you need `neon`'s admin account too. Tailscale validates SSH tests when you save the policy; use the revert option or the configuration logs if a change goes wrong.

If you have write access to the repository, make the change in `playbooks/fleet/files/tailscale-policy.hujson`, commit it with a message describing the emergency, and run the playbooks. If you do not, the admin-console edit is sufficient for the emergency, but record what you changed so it can be folded back into the repository later.

## Audit traces

- Tailscale **configuration audit logs** record changes to tailnet configuration: policy edits, role changes, auth-key/API-token creation, device approvals, and sharing changes. They include the actor, action, target, and time; they are available on all plans, cover the most recent 90 days, and appear under Logs → Configuration logs in the admin console. They can be exported via the API or streamed. See [Configuration audit logging](https://tailscale.com/docs/features/logging/audit-logging).
- Configuration audit logs do **not** record each SSH command or session. Host-side logs on the target (`journalctl`, authentication and `sudo` logs) record the root login and commands. If full SSH session recording is needed, Tailscale SSH recording can be configured separately.
- A console policy edit shows the actor `fpuhlig@github`; a repository change shows in git history. Please leave Steffen a note describing what you changed and why.
- The `opus`-to-`root@host` path above makes no tailnet configuration changes, so expect nothing in the configuration audit log for the login itself; the target host logs record it.

## After the emergency

- Revert any temporary policy or key changes, and confirm the repo policy matches the live tailnet.
- Tell Steffen what you did, or leave a note in the repository.
- Do not leave broad or temporary rules in place.

## Links

- Tailscale admin console: <https://login.tailscale.com/admin>
- Tailscale access controls: <https://login.tailscale.com/admin/acls>
- User roles: <https://tailscale.com/kb/1138/user-roles>
- Changing user roles and Owner limitations: <https://tailscale.com/docs/features/sharing/how-to/change-role>
- Configuration audit logging: <https://tailscale.com/docs/features/logging/audit-logging>
- Opus first connection: [`fpuhlig-opus-first-connection.md`](fpuhlig-opus-first-connection.md)
- Tailscale identity and access ADR: [`adr/0002-tailscale-identity-and-access.md`](adr/0002-tailscale-identity-and-access.md)
- Tailscale identity runbook: [`tailscale-identity-migration.md`](tailscale-identity-migration.md)
