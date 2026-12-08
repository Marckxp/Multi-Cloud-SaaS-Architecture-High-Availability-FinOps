# 0012 · Reference data ships as a static file, not as a database or object storage

- **Status:** accepted
- **Context:** the client needs read-only lookup data that works offline, at zero cost.
- **Decision:** a compressed SQLite file is served by its own static-assets Worker, with no script. The client downloads it, checks size and hash, and keeps it apart from the user's database.
- **Alternatives considered:** the cloud document database (billed per read) and object storage on a paid plan; also the same Worker as the web app, which would tie every data update to a web release.
- **Consequences:** requests are free and updates are independent of the app. The web app needs the extra origin in its content security policy and cross-origin rules on the data Worker.
