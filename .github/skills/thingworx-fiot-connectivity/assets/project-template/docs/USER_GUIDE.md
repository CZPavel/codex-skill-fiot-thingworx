# USER GUIDE

## 1. Discovery
Nejdriv doplnte:
- `THINGWORX_BASE_URL`
- `THINGWORX_APP_KEY`
- `THINGWORX_THING`, `THINGWORX_PROPERTY`, `THINGWORX_SERVICE`
- TLS/mTLS pozadavky

## 2. Scaffold
```powershell
python .github/skills/thingworx-fiot-connectivity/scripts/scaffold_project.py --output .\out_connector
```

## 3. Lokalne overeni
```powershell
python src/main.py --help
python C:\Users\P.J\.codex\skills\.system\skill-creator\scripts\quick_validate.py .github/skills/thingworx-fiot-connectivity
```

## 4. Instalace skillu
```powershell
python C:\Users\P.J\.codex\skills\.system\skill-installer\scripts\install-skill-from-github.py --repo CZPavel/codex-skill-fiot-thingworx --path .github/skills/thingworx-fiot-connectivity --name thingworx-fiot-connectivity
```

## 5. Bezpecnost
- Bez schvaleni neuploadovat extensions.
- Bez schvaleni nemanipulovat s app keys nebo rolemi.
- Tajemstvi neukladat do git.
