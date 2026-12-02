# Scoop bucket of DamienDrash

| App | What it is | Install |
|---|---|---|
| [404ME – Person not found](https://github.com/DamienDrash/404me) | free, local software that asks data brokers to delete your personal data under the GDPR (alpha; the letters are not legal advice) | `scoop install damiendrash/404me` – command line and MCP server |
| [Sayglyph](https://github.com/DamienDrash/sayglyph) | free, local dictation: hold right Ctrl, speak, release – clean text in any app (alpha on Windows) | `scoop install damiendrash/sayglyph` – desktop app and `sayglyph` command |

```powershell
scoop bucket add damiendrash https://github.com/DamienDrash/scoop-bucket
```

The name you give the bucket is up to you; earlier instructions used `404me`, which keeps working (`scoop install 404me/404me`).

Each manifest is generated per release by the app's `scripts/packaging/generate.py` and tested in the app's own repository before it is copied here. Please open issues in the app's repository.
