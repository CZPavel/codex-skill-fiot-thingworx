# Codex Skill: FIOT / ThingWorx Connectivity

Samostatny repozitar pro skill `thingworx-fiot-connectivity`.
Repo obsahuje workflow pro bezpecny appKey-based connector mezi lokalnim systemem a FIOT/ThingWorx.

## Kdy pouzit
- Integrace na FIOT/ThingWorx (`Thing`, `Property`, `Service`).
- REST bridge s healthcheck, write-property nebo invoke-service.
- Scenare s TLS/mTLS a appKey autentizaci.

## Kdy nepouzit
- Ciste frontend/UI bez backend integrace.
- Neodsouhlasene produkcni zasahy do uzivatelu, klicu a extension deploye.

## Struktura
- `.github/skills/thingworx-fiot-connectivity/SKILL.md`
- `.github/skills/thingworx-fiot-connectivity/references/`
- `.github/skills/thingworx-fiot-connectivity/scripts/scaffold_project.py`
- `src/`
- `docs/`

## Instalace skillu
```powershell
python C:\Users\P.J\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo CZPavel/codex-skill-fiot-thingworx --path .github/skills/thingworx-fiot-connectivity --name thingworx-fiot-connectivity
```

## Validace
```powershell
python C:\Users\P.J\.codex\skills\.system\skill-creator\scripts\quick_validate.py .github/skills/thingworx-fiot-connectivity
python .github/skills/thingworx-fiot-connectivity/scripts/scaffold_project.py --help
python src/main.py --help
```
