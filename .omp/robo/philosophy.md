dash is one Go binary with an embedded SPA. Integrations are optional; a missing cluster MUST NOT disable unrelated plugins.

- Keep integration logic in `internal/plugins/<id>` behind `internal/plugin/plugin.go`. Use `Host.Go` for pollers and guarded `Host.HTTPClient` or `Host.Dial` for plugin connections. Demo twins use `internal/demo/world`, never live services.
- Preserve setting precedence: defaults < saved UI < file < environment. Use `secret.Value` with `dash:"secret"` for secret settings. Errors name the field, not its value or upstream text. Use only neutral examples (`example.com`, `192.0.2.0/24`).
- SSH stays read-only with pinned host keys. Only rollout restart, Flux reconcile and expiring Alertmanager silences write upstream, each opt-in, administrator-only and audited. Changes to what dash connects to, stores or exposes need a new `docs/adr/` record, not edits to accepted decisions.
- Change sources, not generated output by hand. Include the corresponding `make generate` results listed in `docs/development.md` with the change.
