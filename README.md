# A1Edit for Scoop

```powershell
scoop bucket add a1edit https://github.com/panelab/scoop-bucket
scoop install a1edit/a1edit
```

`scoop update a1edit` updates it. A1Edit needs the Microsoft Visual C++ runtime: `scoop install extras/vcredist2022` if it isn't installed.
This bucket is updated by the release job in [panelab/a1edit](https://github.com/panelab/a1edit).
