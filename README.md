# Installing a new license for Vault Enterprise

## Assumptions:

1. The Vault license exists in `/etc/vault.d/vault.hclic`.
2. The Vault configuration has a `license_path` parameter that points to the Vault license path in (1) above.
3. Vault is managed in `systemd`.

## Steps:

1. Save the old license file (optional).

```
cp /etc/vault.d/vault.hclic /etc/vault.d/vault.hclic.old
```

2. Write the new Vault license to your license file (`/etc/vault.d/vault.hclic`).

3. Validate the new license.

```
vault license inspect /etc/vault.d/vault.hclic
```

Confirm that the license file houses the new license.

4. Reload Vault (sending it the HUP signal).

```
systemctl reload vault
```

5. Examine the Vault service.

```
systemctl status vault
```

You will note that there is message indicating `licensing update`.

6. Repeat for all servers in this and other clusters.
