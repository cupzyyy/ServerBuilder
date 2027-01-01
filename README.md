# ServerBuilder

Server build APK untuk Build Bot, jalan di GitHub Actions.

## Workflow

- **`build.yml`** — build APK dari ZIP project Flutter.
  Inputs: `zip_url`, `tag`, `build_type` (`debug` / `release`).
  Hasil APK di-upload sebagai artifact `apk-build-<tag>`.
- **`web2apk.yml`** — ubah website jadi APK WebView.
  Inputs: `web_url`, `app_name`, `icon_url` (PNG, opsional).
  Hasil APK di-upload sebagai artifact `apk-web2apk`.

Kedua workflow di-trigger oleh bot lewat `workflow_dispatch` di branch `main`,
lalu bot mengambil artifact APK-nya dan mengirimkannya ke user di Telegram.
