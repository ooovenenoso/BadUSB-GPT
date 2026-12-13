# Maintainer Notes

`ooovenenoso` is the sole maintainer and approves all changes and experiment confirmations.

Only GPT models hosted directly by OpenAI are in scope. Do not add alternate providers, proxies or fallback models. The standalone report demo must stay offline and use synthetic data only.

## Payload style

- Start with `REM` comments that identify purpose and authorized-use requirements.
- Keep the public payload structurally hardcoded for API key, base URL, and model.
- Commit only the safe API key placeholder `PASTE_OPENAI_API_KEY_HERE`; never commit a real API key.
- Keep model names easy to edit directly in the payload.
- Add clear error handling for missing placeholder replacement.
- Escape generated report content before writing HTML.

## Checks

```bash
python scripts/generate_payloads.py
python scripts/validate_payloads.py
```
