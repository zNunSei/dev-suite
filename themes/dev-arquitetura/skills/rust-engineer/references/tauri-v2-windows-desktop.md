# Tauri v2 — Windows Desktop Packaging, ACL & Native Dialogs

Gotchas críticos validados em produção com Tauri v2 + WebView2 (Windows) + OAuth/Supabase.

## 1. Build Standalone `.exe` no Windows (Gotcha do `custom-protocol`)

- **NUNCA** gere um executável standalone rodando `cargo build --release` diretamente em `src-tauri/`.
- Sem a feature `tauri/custom-protocol`, o binário compilado continua apontando para `devUrl` (`http://localhost:5173`) e abre com tela de erro `ERR_CONNECTION_REFUSED` fora do modo dev.
- **Comando correto:**
  ```powershell
  npx.cmd tauri build --no-bundle
  ```
  Isso compila o frontend (`dist/`), ativa `tauri/custom-protocol` automaticamente e embute os assets no binário em `src-tauri/target/release/<app>.exe` (ou use `npx.cmd tauri build` para gerar instalador NSIS/MSI).

## 2. Capabilities (ACL) com OAuth em Origem Remota

Quando o app Tauri autentica via OAuth (ex.: Google/Supabase) e a WebView navega para a URL de produção (`https://app.vercel.app`), a origem ativa deixa de ser `http://tauri.localhost`.

- **Sintoma:** Comandos nativos falham com `Command <nome> not allowed by ACL`.
- **Correção:** Em `src-tauri/capabilities/default.json`, declarar explicitamente `remote.urls` restrito apenas às origens HTTPS confiáveis da própria aplicação (nunca wildcard amplo):
  ```json
  {
    "identifier": "default",
    "windows": ["main"],
    "remote": {
      "urls": ["https://meu-app.vercel.app/*", "https://meu-app.vercel.app"]
    },
    "permissions": [
      "core:default",
      "allow-save-file-with-dialog"
    ]
  }
  ```
- Para **comandos customizados (`#[tauri::command]`)**, criar/registrar a permissão correspondente (ex.: `src-tauri/permissions/allow-save-file-with-dialog.toml` com `commands.allow = ["save_file_with_dialog"]`) e referenciá-la na capability.

## 3. Salvar PDF/CSV com Diálogo Nativo (Menor Privilégio)

- Em vez de conceder escopos amplos de `plugin-fs` ao frontend (especialmente problemático em origens remotas pós-OAuth), exponha um único comando Rust `save_file_with_dialog(default_name, filter_name, extensions, bytes)` usando `rfd::FileDialog::new().save_file()` + `std::fs::write(&path, &bytes)`.
- **Vantagens:**
  1. Menor privilégio real — o frontend não escolhe caminhos arbitrários; o próprio usuário escolhe o destino no diálogo nativo do Windows.
  2. Funciona de forma idêntica em `http://tauri.localhost` e na origem HTTPS de produção.
  3. Permite validar integridade antes de gravar (ex.: verificar cabeçalho `%PDF-` em exports PDF e converter `Blob` → `Uint8Array` / `number[]` de forma segura).
  4. Retorna `Ok(None)` limpo quando o usuário cancela o diálogo (nunca lançar erro em cancelamento).

## 4. Transparência Real & Blur Nativo (`window-vibrancy`)

- **Janela transparente:** em `src-tauri/tauri.conf.json`, defina `"transparent": true` na janela principal e mantenha `html`, `body`, `#root` e o container base com `background: transparent !important;`.
- **Blur real do Windows (Acrylic/Mica):** CSS `backdrop-filter: blur(...)` **não** desfoca janelas/wallpaper fora do WebView2. Use `window-vibrancy` no `.setup(...)` do Rust:
  ```rust
  #[cfg(target_os = "windows")]
  {
      use tauri::Manager;
      if let Some(window) = app.get_webview_window("main") {
          let _ = window_vibrancy::apply_acrylic(&window, Some((18, 18, 20, 70)));
      }
  }
  ```
- **Troca de tema:** alterações em `tauri.conf.json` ou `src-tauri/src/lib.rs` exigem novo build `.exe`; ajustes puros de CSS atualizam na hora na web/Vercel.

## 5. Auto-Update Assinado (`tauri-plugin-updater`) com Repositório Privado

- Instale `@tauri-apps/plugin-updater` e `@tauri-apps/plugin-process` + crates `tauri-plugin-updater = "2"` e `tauri-plugin-process = "2"`.
- Libere `"updater:default"` e `"process:allow-restart"` em `src-tauri/capabilities/default.json`.
- **Chave de assinatura fora do Git:** gere com `npx.cmd tauri signer generate --ci -w "$env:USERPROFILE\.tauri\<app>.key" -f`. Salve apenas a `.pub` em `tauri.conf.json` (`plugins.updater.pubkey`).
- **Repo privado + releases públicos:** crie um segundo repositório público vazio (`<app>-releases`) e publique apenas instaladores + `latest.json` via `tauri-apps/tauri-action@v0` com `RELEASES_REPO_TOKEN` (`Contents: Read and write`). Nunca embuta tokens GitHub no `.exe`.
- **Secret de senha vazia:** se a chave não tiver senha, **não crie** o secret `TAURI_SIGNING_PRIVATE_KEY_PASSWORD` no GitHub Actions (ausente vira `""`).
- **Build & release:** use `npm.cmd`/`npx.cmd` no PowerShell 5.1. O primeiro `tauri:build` com novos crates Rust baixa WiX/NSIS e compila tudo (~11–13 min); os seguintes reaproveitam `src-tauri/target/release`. Para lançar nova versão, sincronize `"version"` em `package.json`, `src-tauri/tauri.conf.json` e `src-tauri/Cargo.toml`, faça commit e `git tag vX.Y.Z && git push origin main --tags`.
