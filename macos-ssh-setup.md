# Secure Enclave SSH key on a new Mac (sc_auth)

How to set up an SSH key that lives in the Mac's Secure Enclave, is unlocked by Touch ID, and survives reboots without needing `ssh-add`.

**Requires:** macOS Tahoe (26) or later and a Mac with a Secure Enclave and Touch ID.

> Non-exportable keys (`p-256-ne`) cannot be moved between machines. Every new Mac gets a **new** key, and you register its public key everywhere again. That is the point of the key type.

---

## 1. Create the key in the Secure Enclave

```bash
sc_auth create-ctk-identity -l ssh -k p-256-ne -t bio
```

- `-l ssh`: label for the key
- `-k p-256-ne`: P-256, **non-exportable**, generated inside the Secure Enclave
- `-t bio`: Touch ID is required on every use (`-t none` = no prompt, still non-extractable)

Confirm it exists:

```bash
sc_auth list-ctk-identities          # shows the key and its hash
sc_auth list-ctk-identities -t ssh   # shows the SSH fingerprint
```

## 2. Write the key handle to `~/.ssh`

This writes a _stub_ file that only points at the Secure Enclave key. The private key never leaves the chip.

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh
cd ~/.ssh
SSH_SK_PROVIDER=/usr/lib/ssh-keychain.dylib ssh-keygen -K -N ""
```

- When it asks **"Enter PIN for authenticator:"**, just press **Enter**. There is no PIN; it's a generic FIDO prompt.
- Check the filename it wrote (`ls ~/.ssh`), something like `id_ecdsa_sk_rk_ssh` plus `.pub`.

Optional: give it a stable name and a comment that says which machine it belongs to:

```bash
mv ~/.ssh/id_ecdsa_sk_rk_ssh     ~/.ssh/id_se
mv ~/.ssh/id_ecdsa_sk_rk_ssh.pub ~/.ssh/id_se.pub
ssh-keygen -c -f ~/.ssh/id_se -C "duarte@$(scutil --get LocalHostName) (secure enclave)"
```

(If `ssh-keygen -c` complains about the sk key, just edit the comment at the end of `id_se.pub` by hand.)

## 3. Environment variable

Add this to `~/.zprofile` so `ssh`, `ssh-add` and `ssh-keygen` all find Apple's provider:

```bash
export SSH_SK_PROVIDER=/usr/lib/ssh-keychain.dylib
```

## 4. `~/.ssh/config`

```
Host *
  SecurityKeyProvider /usr/lib/ssh-keychain.dylib
  IdentityFile ~/.ssh/id_se
  # Reuse one authenticated connection per host for 10 min (fewer Touch ID prompts)
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 10m
```

`ssh host` now asks for Touch ID directly, including right after a reboot, with no `ssh-add` needed.

## 5. Register the new public key

```bash
cat ~/.ssh/id_se.pub    # starts with sk-ecdsa-sha2-nistp256@openssh.com
```

- **GitHub / GitLab:** add it under SSH keys. Both accept `sk-ecdsa` keys.
- **Linux servers / homelab:** `ssh-copy-id -i ~/.ssh/id_se.pub user@host` (needs password auth or another working key), or append it to `~/.ssh/authorized_keys` by hand.
- **Remove the old machine's key** from those places once the new one works.

Test:

```bash
ssh -T git@github.com
ssh user@some-server
```
