# SigmaOS-atlauncher

SigmaOS integration component for **ATLauncher**.

## Commands

```bash
sigmaos-atlauncher install   # install package + deploy defaults
sigmaos-atlauncher deploy    # copy config templates to $HOME
sigmaos-atlauncher status    # binary/package/config report
sigmaos-atlauncher reset     # remove deployed config
sigmaos-atlauncher open      # launch the application
```

## Design

- Shell-based component manager (Omarchy-style per-app repos)
- Secure defaults; no secrets stored
- Deterministic `test.sh` with isolated `$HOME`
