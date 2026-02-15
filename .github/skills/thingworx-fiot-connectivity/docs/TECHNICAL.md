# TECHNICAL

## Scope
Skill pokryva appKey-based komunikaci s FIOT/ThingWorx a scaffold konektoru.

## Integracni pattern
- Healthcheck endpoint.
- Write-property endpoint.
- Invoke-service endpoint.

## Security baseline
- `x-thingworx-session=false` pro aplikacni REST volani.
- `appKey` v hlavicce, bez user session.
- TLS verify zapnute; mTLS jen podle prostredi.
- Secrets pouze z env/secret manager.

## Runtime baseline
- Timeout 5-15s (default 10s).
- Retry 2-4 (default 3) s exponential backoff.
- Log endpoint/status/latency/retry count/correlation id.

## Troubleshooting
- 401/403: appKey scope nebo prava.
- TLS chyba: cert chain / hostname mismatch.
- 404: spatny endpoint Thing/Property/Service.
- Session issue: chybejici `x-thingworx-session=false`.
