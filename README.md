# woom-policy

アプリ「woom」の**利用規約**と**プライバシーポリシー**を、インターネット上に公開するためのリポジトリです。

Google Play と App Store は、アプリを出すときに「プライバシーポリシーが読めるURL」の登録を必須にしています。そのためのページです。

## ⚠️ このフォルダーのHTMLは直接編集しないでください

`.html` は**自動で作られる**ファイルです。ここで直しても、次に作り直したときに元に戻ってしまいます。

**本文の正解は `ivf_app/docs/` にある2つのファイルです。**

| 直したいもの | 直すファイル |
| --- | --- |
| 利用規約 | `ivf_app/docs/terms-of-service.md` |
| プライバシーポリシー | `ivf_app/docs/privacy-policy.md` |

## 本文を直したときの手順

1. `ivf_app/docs/` の `.md` を直す
2. `ivf_app` のフォルダーで、次のコマンドを実行する

   ```
   npm run sync-legal
   ```

   これで **アプリの中の表示** と **このフォルダーのHTML** の両方が作り直されます

3. プライバシーポリシーを直した場合は、`ivf_app/src/db/settings.ts` の `POLICY_VERSION` を
   新しい「最終改訂日」と同じ値に書き換える

   （ここを忘れると、改訂しても利用者に改めて同意をお願いできません）

4. このフォルダーの変更をコミットして GitHub に反映する

## 中身

| ファイル | 中身 |
| --- | --- |
| `index.html` | 2つのページへの入口 |
| `terms-of-service.html` | 利用規約 |
| `privacy-policy.html` | プライバシーポリシー |
| `.nojekyll` | GitHub にHTMLをそのまま配ってもらうための目印（中身は空でよい） |

外部のCSSやフォントは一切読み込んでいません。ページを開いた人の情報が、どこか別のサーバーへ送られることがないようにするためです。

## 公開のしかた（GitHub Pages）

GitHub に公開用のリポジトリを作り、このフォルダーの中身を置いて、Pages を有効にします。

1. GitHub で **新しいリポジトリ**を作る
   - 名前: `woom-policy`
   - 公開設定: **Public**（Private だとページを配れません）
   - README などを追加する項目は**チェックしない**
2. このフォルダーで、GitHub が表示する手順のとおりに `git remote add` と `git push` を実行する
3. GitHub のリポジトリ画面で **Settings → Pages** を開く
4. **Source** を `Deploy from a branch`、**Branch** を `main` / `/ (root)` にして **Save**
5. 数分待つと、次のURLで見られるようになる

   ```
   https://<GitHubのユーザー名>.github.io/woom-policy/
   ```

### 公開できたら

| 出す先 | 登録するURL |
| --- | --- |
| Play Console のプライバシーポリシー欄 | `https://<ユーザー名>.github.io/woom-policy/privacy-policy.html` |
| App Store Connect の利用規約（EULA）欄 | `https://<ユーザー名>.github.io/woom-policy/terms-of-service.html` |

**公開したら、`ivf_app/docs/privacy-policy.md` の冒頭にある利用規約へのリンクを、実際のURLに書き換えてください。**
（いまは同じフォルダー内のファイルを指しているため、アプリの中では文字だけが表示され、リンクとしては働きません）
