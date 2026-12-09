# Security policy

LogSentinel handles untrusted input (log files) and sends data to a third-party LLM API, so security reports are welcome.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. Do not open a public issue for a security problem.

Useful details: what you did, what happened, what you expected, and a minimal log file that reproduces it (synthetic data only, never real logs or secrets).

## In scope

- Secrets, IP addresses or e-mails that reach the API although redaction is on
- Log content that escapes the `<log>` or `<facts>` data blocks or changes the model's instructions
- Secrets that appear in the UI or in exported reports
- Crashes or excessive resource use caused by a crafted log file

## Out of scope

- The limitations listed in the README, for example usernames and hostnames not being redacted, or the injection warning being a heuristic
- The behaviour of the Gemini API itself

This is a portfolio project without a production deployment or a guaranteed response time.
