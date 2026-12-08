# Bank Statement Text Parser

BETA. Parses MT940 and CSV bank statement text (English, French and Arabic headers, Arabic digits) into JSON with a balance check. Not supported: PDF, OCR, camt.053, OFX. Tested on synthetic samples only.

## Endpoints
- `GET /health`
- `GET /v1/formats`
- `POST /v1/parse`

Hosted version on RapidAPI (free plan): https://rapidapi.com/salatrirtech/api/bank-statement-text-parser . The free host (https://bank-statement-parser-ef8a.onrender.com) may sleep (about 1 min cold start).

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production. MIT license.
