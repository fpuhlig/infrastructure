# First connection to `opus` as `fpuhlig`

No server password or new SSH key is needed: your Tailscale identity (`fpuhlig@github`) is allowed to connect as `fpuhlig` on `opus`, and your public GitHub keys (`https://github.com/fpuhlig.keys`) are authorized for key-based SSH too.

1. Check that Tailscale is connected with your `fpuhlig@github` identity:

   ```sh
   tailscale status
   ```

2. Connect over Tailscale SSH:

   ```sh
   ssh fpuhlig@opus
   ```

   If the MagicDNS name `opus` does not resolve, use its Tailscale IP from `tailscale status`. Key-based fallback, using the private key for one of your GitHub public keys:

   ```sh
   ssh -i <path-to-private-key> fpuhlig@opus
   ```

3. Verify the account and passwordless sudo:

   ```sh
   id           # includes sudo and docker
   sudo -n true
   ```

The account has no password set (`passwd` status `L`). If you want password login later, run `passwd` on `opus` after logging in.
