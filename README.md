# ai-science-inquiry-writer v1.0.0

**AI 與科學探究文章生成 Skill**

協助研究並撰寫具來源佐證的繁體中文公開文章，結合 AI 素養與科學探究、課堂實作、科展、生物多樣性、環境教育或動手實驗。核心定位為「AI 提供候選答案或資料整理，學生以觀察、查證、比較與解釋形成科學結論」。

## 核心特色
- 臺灣繁體中文與臺灣教育語境（預設 2,000–3,000 字，面向國小高年級至國中教師）
- 8 步驟探究事件鏈與 5–10 筆官方／學術優先來源查證
- 明確區分 AI 輔助與學生責任，避免相關誤判為因果
- 每次完成固定輸出可下載之 UTF-8 純文字檔與獨立 HTML 檔，並支援部署至 GitHub Pages

## 目錄結構
```text
ai-science-inquiry-writer/
├── SKILL.md
├── README.md
├── VERSION
├── agents/
│   └── openai.yaml
└── references/
    └── editorial-standard.md
```

## 快速使用
對 Agent 說：
```text
使用 ai-science-inquiry-writer 撰寫一篇結合 AI 素養與校園科學探究的文章。
```
