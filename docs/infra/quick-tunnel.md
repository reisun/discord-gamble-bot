# 固定 URL の Cloudflare Tunnel 接続仕様

- 公開接続先は `https://discord-gamble-bot.reisun.dev`。トンネルを再起動しても URL は変わらない。
- GitHub Pages 起動時に BASE_URL 下の `config.json` を `cache: no-store` で取得する。
- `apiBaseUrl` は完全な HTTPS URL。認証情報・クエリ・フラグメントを拒否する。
- 本番で欠落・不正な設定は画面にエラーを表示し、旧リバプロには接続しない。開発モードでは従来のローカル接続設定を使う。
- Pages ワークフローに固定 URL を既定値として管理する。`workflow_dispatch` の `api_base_url` は一時的な上書きに使える。旧 Repository Variable `QUICK_TUNNEL_URL` は参照しない。生成した `config.json` はコミットしない。
- API とトンネルの起動だけでは Pages を更新しない。URL が固定のため、起動時同期・常時監視・周期同期は不要。

## API

トンネルの接続先は `server:3000`。公開 API は `/api`、ヘルスチェックは `/api/health`。画面は `apiBaseUrl` に `/api` を追加する。公開リスナーに Bot 専用 `/internal` は登録しない（404）。Bot はホスト非公開の内部リスナー `server:3002` に `BOT_API_BASE_URL` で接続し、`/internal/api/auth/token` からトークンを取得する。同じ内部リスナーで通常の `/api` もトークン認証付きで提供する。CORS 許可オリジンの既定値は `https://reisun.github.io`。

## リスナー分離の検証

Server のテストは `DATABASE_URL` を指定して専用の一時 PostgreSQL に接続できる。本番 DB を使用しない。公開 `/internal/api/auth/token` は 404、公開 `/api/auth/token` の未認証要求は 401。内部リスナーで取得したトークンは公開・内部の通常 API で検証される。内部の通常 API も未認証の管理操作を拒否する。Compose は内部ポート 3002 をホスト公開しない。

## 起動・停止と Pages の更新

プロジェクトのルートから実行する。

```bash
# API と固定トンネルを明示的に起動（Pages は更新しない）
python3 ../web-publishing/scripts/named-tunnels.py start discord-gamble-bot
# トンネルだけ停止（API・データ volume は維持）
python3 ../web-publishing/scripts/named-tunnels.py stop discord-gamble-bot
# 必要時のみ、公開ヘルス確認後に Pages の再デプロイを要求
python3 ../web-publishing/scripts/named-tunnels.py sync discord-gamble-bot
```

Pages は既定ブランチへの push でも固定 URL を使ってデプロイされる。再起動ごとの変数更新や GitHub 専用 PAT は不要。再デプロイ完了後に画面を再読み込みする。

共有設定は `../web-publishing/tunnels/discord-gamble-bot.yml`。互換性のため Compose サービス名 `quick-tunnel` を維持するが、実体は固定の named tunnel であり、Quick Tunnel の URL 発行要求は送らない。`restart: "no"` とし、停止・失敗後に自動起動しない。

トンネルコンテナへは当該トンネルの接続用トークンファイルだけを読み取り専用で渡す。Cloudflare 初期設定用 API トークンや GitHub 認証は渡さない。初期設定・認証更新・ログの確認方法は `../web-publishing/README.md` と `../web-publishing/docs/security-auth.md` を参照する。

この文書のファイル名は既存リンクとの互換性のため `quick-tunnel.md` を維持する。
