## 18. Performance and Reliability Tips

- Keep module `start` work lightweight; move heavy operations to async tasks.
- Avoid blocking main actor in UI modules.
- Ensure module `stop` is idempotent and cheap.
- Guard against duplicate event subscriptions and leaked tokens.
- Prefer deterministic registration and manifest discovery at launch.
