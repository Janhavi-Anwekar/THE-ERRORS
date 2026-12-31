# Environment configuration

On a fresh installation create `01_Source_Code/Backend/.env` from the adjacent `.env.example`. Run the API from that Backend directory. Replace the sample password and authentication secret before use.

```dotenv
CIVIC_API_ENVIRONMENT=development
CIVIC_API_POSTGRES_HOST=localhost
CIVIC_API_POSTGRES_PORT=5432
CIVIC_API_POSTGRES_DB=civicresolve_eval
CIVIC_API_POSTGRES_USER=postgres
CIVIC_API_POSTGRES_PASSWORD=<your local database password>
CIVIC_API_AUTH_SECRET=<a unique random secret of at least 32 characters>
CIVIC_API_ENABLE_DEV_OTP=true
CIVIC_API_DEV_OTP_LOG_PATH=.dev_otp.log
CIVIC_API_COOKIE_SECURE=false
```

For a **new installation only**, generate a random value locally with `py -3.11 -c "import secrets; print(secrets.token_urlsafe(48))"`. Keep it private and stable. Changing it can invalidate existing sessions and staff MFA enrollment. If `CIVIC_API_DATABASE_URL` is set, it takes precedence over the individual PostgreSQL settings. Check the target before migrating.

Leave AI settings blank for the manual demo. Keep local OTP logging and HTTP cookies restricted to development. Never share the environment file, OTP log, staff activation codes or authenticator secrets.


## Connections

- Set `VITE_API_BASE_URL` in the frontend terminal to `http://localhost` for Nginx or `http://localhost:8000` for direct development. Never put secrets in Vite variables.
- Configure `CIVIC_API_AI_BASE_URL` and, where applicable, `CIVIC_API_AI_API_KEY` only on the backend. Use an authorized GrievanceAI deployment.
- Historical recommendations use `GRIEVANCE_AI_HISTORICAL_RETRIEVAL_KEY` and `GRIEVANCE_AI_HISTORICAL_SYNC_KEY`. Verified resolutions use `GRIEVANCE_AI_RAG_RETRIEVAL_KEY` and `GRIEVANCE_AI_RAG_SYNC_KEY`. Keep all four distinct. Leave sync workers off during evaluation.
- Hotspot analysis uses `GRIEVANCE_AI_HOTSPOT_ANALYSIS_KEY`. Optional duplicate matching uses `CIVIC_API_INCIDENT_EMBEDDING_URL` and `CIVIC_API_INCIDENT_EMBEDDING_KEY`.
- See the [integration notes](../02_Documentation/README.md#optional-integrations) for prerequisites. Never distribute the local database, credentials, logs or activation codes.
