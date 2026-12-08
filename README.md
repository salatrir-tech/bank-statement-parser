# Bank Statement Text Parser

BETA. Free host may sleep (about 1 min cold start). Parses MT940 and CSV bank statement text (English, French, Arabic headers, Arabic digits) into JSON with a balance check. No PDF, OCR, camt.053 or OFX. Tested on synthetic samples only.

## Endpoints
- GET /health: Health check
- GET /v1/formats: List supported formats
- POST /v1/parse: Parse statement text

Run: `npm install && npm test && npm start`. Set RAPIDAPI_PROXY_SECRET in production.

MIT license.
