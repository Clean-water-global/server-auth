# Odoo 20.0 ports

This maintenance branch is based on [OCA/server-auth at 80970a49b](https://github.com/OCA/server-auth/tree/80970a49bd00538216a6dd6ab1e4cb5babc45017).
The original copyright notices and module licenses apply.

JWT authentication follows Odoo 20 HTTP dispatch and uses `ir.access` for
validator configuration. Set a separate secret or public key on each validator.
Application-specific subject formats and user policies belong in a downstream
module overriding the validator.

## Source revisions

| Module | Original source | Version in this fork |
| --- | --- | --- |
| `auth_jwt` | [OCA/server-auth at 057606b0f](https://github.com/OCA/server-auth/tree/057606b0f3d8dde0a1ea9735f649fe886e730705/auth_jwt) | 20.0.1.0.0 |

## Verification

Use a disposable Odoo 20 database with demo records and the required repositories on the add-ons path. Run the module tests after installation.

```sh
odoo-bin -d oca_test --with-demo -i auth_jwt \
  --test-tags=/auth_jwt --stop-after-init
```
