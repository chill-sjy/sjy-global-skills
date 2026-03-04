# sjy-global-skills

Personal global skills repository.

## Structure

```
skills/
  doc-coauthoring/
  non-project-change-report/
```

Each folder under `skills/` is one skill bundle.

## Install On Another Machine

Use Codex skill installer from a GitHub repo path:

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py --repo <owner>/<repo> --path skills/non-project-change-report
```

For Windows PowerShell:

```powershell
python $env:USERPROFILE\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo <owner>/<repo> --path skills/non-project-change-report
```

After installation, restart Codex.
