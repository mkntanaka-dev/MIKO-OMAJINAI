# 🔮 タロット1枚引き（78枚フルデッキ）

GitHub Pagesで動作する、**HTML1枚完結のタロットカードアプリ**です。  
78枚（大アルカナ＋小アルカナ）対応、正位置・逆位置・キーワード表示・履歴・共有コピー機能付き。

## 🚀 公開方法
1. **GitHubで新しいリポジトリ**を作成（例：`tarot-onecard`）。  
2. この3つのファイルをアップロード：
   - `index.html`（アプリ本体）
   - `README.md`（説明文）
   - `LICENSE`（利用許諾）
3. **Settings → Pages** に移動。  
   - Source: `Deploy from a branch`  
   - Branch: `main` / `(root)` を選択 → Save  
4. 公開URL（例）：`https://ユーザー名.github.io/tarot-onecard/`

## 🃏 機能
- 大アルカナ22＋小アルカナ56＝**計78枚**
- 正位置・逆位置をランダム表示
- キーワード表示ON/OFF
- 履歴表示／共有テキストコピー
- 画像不要・**オフライン動作**・MITライセンス

## 🪶 カスタマイズ
- 文章調整：`DECK`配列の `up` / `rev` / `k` を編集
- デザイン変更：CSSの変数（`--accent` 等）を調整
- 画像カード化：後から `<img>` を置けば対応可能

## ⚖️ ライセンス
MIT License（商用利用・改変・再配布すべて自由）。  
クレジット表記は任意です。

© 2025 Miko Tarot Project
