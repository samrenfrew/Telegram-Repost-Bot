# Backlog

- Quiet the `httpx` logger to WARNING. At INFO it logs every getUpdates call with the bot token in the URL, about 60k lines a week.
- Register an application error handler, so network blips during polling log one line instead of a full traceback.
