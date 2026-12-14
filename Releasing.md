`@vict-lab/sakura-cli` の新しいバージョンは、GitHubにバージョンタグをプッシュすると [GitHub Actions](https://github.com/virtual-ict-lab/sakura-cli/actions/workflows/publish.yml) がnpmにステージング（`npm stage publish`）します。メンテナーが二要素認証（2FA）で承認すると公開されます。

## Trusted Publisherを登録する（GitHub Actionsからの初回実行前）

**登録後2日以内に、GitHub Actionsからの初回実行を成功させる必要があります。** 期限が切れた場合は、古い設定を削除して再登録します。

npmのパッケージ設定で「Trusted publishing」から「GitHub Actions」を選び、次の内容で登録します。

| 項目 | 設定値 |
| --- | --- |
| Organization or user | `virtual-ict-lab` |
| Repository | `sakura-cli` |
| Workflow filename | `publish.yml` |
| Environment name | 空欄 |
| Allow `npm publish` | チェックしない（`npm stage publish` のみ使用） |
| Allow `npm dist-tag` | チェックする |

GitHub Actionsは実行時に短時間だけ有効な認証情報を取得します。GitHub Secretsにnpmトークンを登録する必要はありません。詳しくは[npmのTrusted Publishingガイド](https://docs.npmjs.com/trusted-publishers/)を参照してください。

## タグをプッシュして公開する

例として `0.1.0` から `0.1.1` に更新します。

1. 作業ブランチで `npm version patch --no-git-tag-version` を実行します。
2. `package.json` と `package-lock.json` の変更をPRに含め、テストが成功したら `main` にマージします。
3. リリースするコミットでバージョンを確認し、そのコミットにタグを付けてプッシュします。

   ```sh
   git switch main
   git pull --ff-only
   npm pkg get version
   git tag v0.1.1
   git push origin v0.1.1
   ```

4. GitHub Actionsで `publish` ジョブ（`npm stage publish`）の成功を確認します。
5. メンテナーがステージングされた内容を確認し、2FAで承認します（npmjs.comの画面からも承認できます）。

   ```sh
   npm stage list @vict-lab/sakura-cli
   npm stage view <stage-id>
   npm stage approve <stage-id>
   ```

6. `npm view @vict-lab/sakura-cli@0.1.1 version` で公開結果を確認します。

### プレリリース版（dist-tag）を公開する

`latest` を更新せずにテスト版を公開したい場合は、プレリリース識別子付きのバージョンを使います。例として `0.1.1-beta.0` を `beta` タグで公開します。

1. 作業ブランチで `npm version prerelease --preid=beta --no-git-tag-version`（同じ識別子で番号を進める場合は `npm version prerelease --no-git-tag-version`）を実行します。
2. `package.json` と `package-lock.json` の変更をPRに含め、テストが成功したら `main` にマージします。
3. `main` の該当コミットに `v0.1.1-beta.0` タグを付けてプッシュします。
4. GitHub Actionsの完了後、`npm stage list @vict-lab/sakura-cli` と `npm stage approve <stage-id>` で承認します。
5. `npm view @vict-lab/sakura-cli dist-tags` で `beta` に `0.1.1-beta.0` が割り当てられ、`latest` が変わっていないことを確認します。

`publish.yml` は `v数字.数字.数字`（`latest` としてステージング）または `v数字.数字.数字-<識別子>`（先頭の `<識別子>` を npm の `--tag` に指定してステージング）の形式を受け付けます。プレリリースの `<識別子>` は英小文字から始まる英数字・ハイフン（`[a-z][a-z0-9-]*`）で、`latest` 以外の名前にしてください。また、タグが `package.json` のバージョンと一致し、コミットが `main` の履歴に含まれることを確認したうえで、PRと共通の `ci.yml` で検証したアーカイブを再ビルドせずにステージングします。PRでは `ci.yml` だけを実行します。
