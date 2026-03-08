# BI App Real Data Version

このZIPは、アップロード済みのワークシートをそのまま読み込む **Flask + Render 実データ版** です。

## 読み込むデータ
- `data/First-seo_research_lab_dashboard_v2.xlsx`
- `data/Second-seo_research_lab_architecture.xlsx`
- `data/Third-seo_research_lab_input_with_weekly_report.xlsx`

## できること
- 実ワークシートから KPI 集計
- SEO / CV / 売上 / 利益の統合表示
- Article Tracker / Search Console 参照
- Architecture Map の表示
- CSV 出力
- PDF ダウンロード
- Render デプロイ

## フォルダ構成
```text
flask-render-looker-pdf-realdata/
├ app.py
├ requirements.txt
├ render.yaml
├ Procfile
├ .gitignore
├ README.md
├ data/
│  ├ Second-seo_research_lab_architecture.xlsx
│  ├ First-seo_research_lab_dashboard_v2.xlsx
│  └ Third-seo_research_lab_input_with_weekly_report.xlsx
├ instance/
├ templates/
│  ├ base.html
│  └ dashboard.html
└ static/
   └ style.css
```

## ローカル起動
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

## Render デプロイ
1. GitHubにアップロード
2. Renderで新規 Web Service
3. リポジトリ接続
4. `gunicorn app:app` で起動
5. 公開完了

## 主要URL
- `/` ダッシュボード
- `/api/summary` JSON
- `/export/summary.csv` CSV
- `/report/pdf` PDF

## Looker Studio の現実的な接続
このアプリ自体を Looker Studio に直接つなぐのではなく、まず  
**CSV → Google Sheets → Looker Studio**  
の流れにするのがいちばん安定します。

## 次の拡張候補
- Google Sheets 自動同期
- Search Console API 直結
- GA4 API 直結
- フォーム入力
- 認証
- 月報自動生成
