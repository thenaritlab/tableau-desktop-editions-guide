🌐 **Language:** [ไทย](README.th.md) · [English](README.en.md) · [日本語](README.ja.md)

# Tableau Desktop 3エディション比較ガイド

> Public Edition vs. Free Edition vs. Professional Edition（Creator）— 最適なエディションを選ぶための客観的ガイド

---

## 1. 要約（TL;DR）

- **Tableau を学習中、または公開ポートフォリオを作りたい方** → **Public Edition**。無料、最大1,500万行、Tableau Public へパブリッシュ可能。商用利用は不可。
- **個人や社内の非公開データを自分のPCで分析したい方** → **Free Edition**。無期限で無料、行数制限なし、幅広いコネクタ、商用利用可。ただしパブリッシュや共有は不可。
- **Tableau Cloud / Server でパブリッシュ・共同作業が必要な方** → 有償の Creator ライセンスによる **Professional Edition**。
- 3エディションはすべて**同じオーサリングエンジン**を使用し、チャート、ダッシュボード、計算、マップは同一に動作します。
- **多くの個人・小規模チームにおすすめの出発点は Free Edition** です。共有が必要になった時点でアップグレードしてください。

---

## 2. クイック比較表

| 項目 | Tableau Desktop **Public Edition** | Tableau Desktop **Free Edition** | Tableau Desktop **Professional Edition** |
|---|---|---|---|
| 価格 / ライセンス形態 | ✅ 無料（非商用） | ✅ 無料 — トライアル期限なし、有効期限なし、クレジットカード不要 | ⚠️ 有償 — Creator ライセンスに含まれる（定価目安 ≈ US$75/ユーザー/月 Standard、US$115 Enterprise、年間契約 — 価格ページで確認） |
| 対象ユーザー | 学習者、学生、公開データで物語を伝える方 | 非公開データをローカルで分析する個人**および企業** | コンテンツをパブリッシュ・共有・ガバナンスするチーム |
| データソースとコネクタ | ⚠️ 限定：Google Drive、JSON、Excel 2007以降、OData、PDF、空間ファイル、統計ファイル、テキストファイル | ✅ 幅広いコネクタ（ファイル、データベース、クラウド）— ❌ Cloud/Server 上のパブリッシュ済みデータソースは非対応 | ✅ すべてのコネクタ（パブリッシュ済みデータソース含む） |
| データ量 / 行数制限 | ⚠️ データソースあたり1,500万行 | ✅ 無制限 | ✅ 無制限 |
| 保存先 | ✅ ローカル `.twb` / `.twbx` | ✅ ローカル `.twb` / `.twbx` | ✅ ローカル + Cloud/Server |
| プライバシー | ⚠️ ローカルファイルは非公開、パブリッシュしたものは**公開**される | ✅ 完全に非公開 — データはPCの外に出ない | ✅ 非公開、権限とガバナンス付き |
| Tableau Public へパブリッシュ | ✅ | ❌ | ✅ |
| Tableau Cloud / Server へパブリッシュ | ❌ | ❌ | ✅ |
| パッケージドワークブック（.twbx）の他者との共有 | ❌ | ❌ | ✅ |
| ライブデータ更新 | ⚠️ Google Drive のみ、24時間ごとに自動 | ✅ | ✅ |
| クラウドストレージ | ✅ Tableau Public 上に10 GB | ❌ | ✅ Tableau Cloud / Server（ライセンスがある場合） |
| 高度なオーサリング（LOD、表計算、パラメーター、アクション、ストーリー） | ✅ | ✅ | ✅ |
| AI / Agent / Pulse 機能 | ❌（Cloud 側の機能） | ❌（Cloud 側の機能） | ⚠️ Tableau Cloud / Tableau+ 経由（権利を確認） |
| コラボレーションとガバナンス | ⚠️ 公開プロフィールのみ | ❌ | ✅ プロジェクト、権限、サブスクリプション、アラート |
| オフライン利用 | ✅ | ✅ | ✅ |
| 商用利用可否 | ❌ | ✅ | ✅ |
| サポート | ⚠️ ナレッジベース、ドキュメント、コミュニティフォーラム | ⚠️ ナレッジベース、ドキュメント、コミュニティフォーラム | ✅ ライセンス契約に基づくテクニカルサポート |
| 典型的なユースケース | ポートフォリオ、課題、公開データジャーナリズム | 個人分析、中小企業レポート、POC、購入前評価 | エンタープライズBI、ガバナンス付きダッシュボード、組み込み分析 |

凡例：✅ 利用可 · ⚠️ 制限あり / 条件付き · ❌ 利用不可

---

## 3. 各エディションの詳細

### 3.1 Tableau Desktop Public Edition

**概要** — Tableau Public コミュニティプラットフォームに紐づく無料のデスクトップクライアント。旧称「Tableau Public Desktop」。

**対象** — 公開可能なデータを扱う学生、求職者、趣味で分析する方、ジャーナリスト。

**強み**
- フル機能のビジュアルオーサリングを無料で利用可能
- グローバルなギャラリーへパブリッシュし、自身のサイトに Viz を埋め込み可能
- 10 GB のクラウドストレージと、数百万の閲覧者に対応するホスティング
- 学習に使える世界最大の公開ダッシュボードライブラリ

**制限**
- 商用利用のライセンスではない
- コネクタはファイル、Google Drive、OData に限定
- データソースあたり1,500万行の上限
- ライブ更新は Google Drive のみ、24時間に1回
- パブリッシュしたコンテンツは誰でも閲覧可能

**コスト / ライセンス** — 無料。Tableau Public アカウントが必要。

### 3.2 Tableau Desktop Free Edition

**概要** — ローカル分析向けの、無料かつ無期限の Tableau Desktop エディション。Public と Professional の中間に位置します。

**対象** — 公開できないデータ、または Public Edition のコネクタ・行数制限を超えるデータを分析する必要がある、個人・企業を問わずすべての方。

**強み**
- 有償製品と同じオーサリングエンジン：ダッシュボード、マップ、LOD、表計算、予測、R/Python 連携
- ファイルだけでなくデータベースやクラウドソースに接続可能
- 行数制限なし
- ライブ接続と抽出の更新が通常どおり動作
- 商用利用が許可されている
- トライアル期間、有効期限、支払い情報が不要

**制限**
- Tableau Public、Tableau Cloud、Tableau Server へのパブリッシュ不可
- パッケージドワークブックを他のユーザーと共有できない
- Cloud/Server 上のパブリッシュ済みデータソースに接続できない
- Cloud 側の機能（Pulse、Agent、サブスクリプション）は利用不可
- サポートはナレッジベース、ドキュメント、コミュニティフォーラムに限定

**コスト / ライセンス** — 無料。初回起動時に登録フォームの入力が必要。

### 3.3 Tableau Desktop Professional Edition（Creator）

**概要** — 有償の **Creator** ライセンスをアクティベートすることで解放される、フル機能の Tableau Desktop クライアント。Creator ライセンスには Tableau Prep Builder と Tableau Cloud または Server のシートも含まれます。

**対象** — 組織全体でコンテンツをパブリッシュ、スケジュール、共有、ガバナンスする必要があるアナリストやチーム。

**強み**
- Free Edition のすべての機能に加え、Cloud/Server および Tableau Public へのパブリッシュ
- `.twbx` ファイルを同僚と共有可能
- ガバナンスされたパブリッシュ済みデータソースへの接続
- Cloud 機能へのアクセス：Pulse、Agent、サブスクリプション、データアラート（プランによる）
- 公式テクニカルサポート

**制限**
- 年間の有償サブスクリプションが必要。すべての導入に少なくとも1つの Creator が必要
- 価格はプラン（Standard / Enterprise / Tableau+）と導入形態（Cloud / Server）により異なる

**コスト / ライセンス** — 有償。第三者の情報源では ≈ US$75/ユーザー/月（Cloud Standard）から US$115（Enterprise）、年間契約と報告されています。**[公式価格ページ](https://www.tableau.com/pricing)でご確認ください。**

---

## 4. 選択ガイド

```mermaid
flowchart TD
    A[ダッシュボードを他の人に<br>パブリッシュ・共有する必要がありますか？] -->|はい| B{データを公開できますか？}
    A -->|いいえ| F[✅ Tableau Desktop Free Edition]
    B -->|はい、かつ非商用| P[Tableau Desktop Public Edition]
    B -->|いいえ、または業務用| C[Tableau Desktop Professional Edition<br>Creator ライセンス]
    F -->|後で共有が必要に？| C
```

**言葉で表すと**

- **共有が不要**なら → Free Edition
- **公開かつ非商用**の成果物を共有するなら → Public Edition
- **非公開または業務用**の成果物を共有するなら → Professional Edition
- **迷ったら** → Free Edition から始めましょう。ワークブックは後で Professional でそのまま開けます

---

## 5. Tableau Desktop Free Edition から始めるべき理由

1. **費用ゼロ、期限ゼロ。** 14日間トライアルとは異なり有効期限がなく、自分のペースで評価できます。
2. **実データ、実コネクタ。** サンプルスプレッドシートではなく、実際のデータベース（PostgreSQL、SQL Server、Snowflake など）でテストできます。
3. **行数の上限なし。** Public Edition の1,500万行制限は適用されません。
4. **設計上プライベート。** データはどこにもアップロードされず、機密性の高い業務データに適しています。
5. **同一のスキル。** すべてのチャート、計算、ダッシュボードの技法は Professional Edition に1対1で引き継がれます。
6. **より良い購買判断。** Creator ライセンスを契約する前に、チームはローカルで価値を実証できます。

**率直な制限** — Free Edition は*シングルユーザー*向けツールです。ダッシュボードを同僚に渡す、サーバーで更新をスケジュールする、ガバナンスされたデータソースに接続する必要が生じた時点で、Free Edition の範囲を超えています。これは意図された設計で、入口であってゴールではありません。

---

## 6. 移行パス：Free → Professional

| 対象 | 引き継がれる？ |
|---|---|
| `.twb` / `.twbx` ワークブック | ✅ Professional Edition でそのまま開ける |
| 計算フィールド、パラメーター、セット、LOD | ✅ 変更なし |
| データソース接続 | ✅ 同じコネクタ。認証情報の再入力が必要な場合あり |
| 抽出（`.hyper`） | ✅ 再利用可能 |
| ローカルのパブリッシュ履歴 | ❌ Free Edition には存在しない |
| Cloud/Server 上のコンテンツ | ❌ アクティベート後に初めてパブリッシュする必要あり |

**アップグレード方法** — Creator ライセンスを取得し、同じ Tableau Desktop インストール内でアクティベートします。再インストールやファイル変換は不要です。

---

## 7. よくある質問

**Q1. Free Edition はトライアルですか？**
いいえ。有効期限はなく、支払い情報も不要です。

**Q2. Free Edition を業務で使えますか？**
はい。公式ドキュメントには「individuals or businesses」向けと明記されています。一方、Public Edition は商用利用不可です。

**Q3. Free Edition を会社のデータベースに接続できますか？**
はい。データベースとクラウドソースに対応しています。Tableau Cloud/Server 上の*パブリッシュ済み*データソースのみ対象外です。

**Q4. Free Edition で作成した `.twbx` を同僚に送れますか？**
Free Edition ではパッケージドワークブックを他のユーザーと共有できません。Professional Edition が必要です。

**Q5. Free Edition に切り替えると Public Edition のポートフォリオはどうなりますか？**
何も変わりません。Tableau Public プロフィールは残ります。Free Edition から新しいコンテンツをパブリッシュできないだけです。

**Q6. Free と Professional のチャート機能は同じですか？**
はい。オーサリングエンジンは同一で、違いは接続性、共有、サポートです。

**Q7. 学生向けエディションはありますか？**
学生と教員は Tableau Academic Programs を通じて Public Edition に案内されます。最新の条件はアカデミックページでご確認ください。

**Q8. Tableau Pulse や Tableau Agent はどのエディションに含まれますか？**
Public にも Free にも含まれません。これらは対象の有償プランで利用できる Tableau Cloud の機能です。

---

## 8. 公式リファレンス

- [Tableau Desktop Public Edition, Free Edition, and Professional Edition Feature Comparison](https://help.tableau.com/current/pro/desktop/en-us/desktop_comparison.htm) — 比較表の主要な情報源
- [Get Tableau Desktop Free Edition](https://www.tableau.com/products/desktop-free/download)
- [Welcome to Tableau Desktop (Free)](https://www.tableau.com/learn/welcome-tableau-desktop-free)
- [Tableau Public](https://www.tableau.com/products/public)
- [Tableau Pricing](https://www.tableau.com/pricing)
- [Tableau Desktop Technical Specifications](https://www.tableau.com/products/techspecs)
- [Tableau Academic Programs](https://www.tableau.com/academic/students)

---

## 9. 変更履歴と免責事項

| 日付 | 変更内容 |
|---|---|
| 2026-08-31 | 初版公開。Tableau Help の公式比較ページに基づき検証。 |

**最終確認日：2026-08-31。** Tableau の機能、エディションの範囲、価格は変更される場合があります。本ガイドはコミュニティによって維持されており、Salesforce とは無関係です。ライセンスに関する判断の前に、必ず tableau.com で最新情報をご確認ください。
