# AGENTS Instructions

## Validace skillu
```powershell
python C:\Users\P.J\.codex\skills\.system\skill-creator\scripts\quick_validate.py .github/skills/thingworx-fiot-connectivity
python .github/skills/thingworx-fiot-connectivity/scripts/scaffold_project.py --help
python src/main.py --help
```

## Instalacni test
```powershell
python C:\Users\P.J\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo CZPavel/codex-skill-fiot-thingworx --path .github/skills/thingworx-fiot-connectivity --dest C:\PYTHON_test\_skill_split_work\install_test\skills
```

## Publikace
- Zakaz force push.
- Pred releasem aktualizovat `CHANGELOG.md` a `VALIDATION.md`.
- Vzdy overit safe defaults pro appKey + TLS.
