# Scoop bucket for 404ME

[404ME – Person not found](https://github.com/DamienDrash/404me): free, local software that asks data brokers to delete your personal data under the GDPR. Stage: alpha. The letters are not legal advice.

```powershell
scoop bucket add 404me https://github.com/DamienDrash/scoop-bucket
scoop install 404me/404me        # command line and MCP server
```

The desktop app for Windows is on the [releases page](https://github.com/DamienDrash/404me/releases) and, once accepted, in winget (`winget install DamienDrash.404ME`).

The manifest is generated per release by [`scripts/packaging/generate.py`](https://github.com/DamienDrash/404me/blob/main/scripts/packaging/generate.py) and tested in the 404ME repository before it is copied here. Please open issues in the [404ME repository](https://github.com/DamienDrash/404me/issues).
