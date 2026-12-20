# Skill

CSChangtw 的 AI 技能集。每個資料夾是一個技能（`SKILL.md` 加上參考檔、腳本與範本），可用於 Claude Code、Claude.ai 及其他支援 Agent Skills 的平台。

## 技能

| 技能 | 用途 |
|---|---|
| [`agent-designer`](agent-designer/) | 把一個領域的工作流程（例如一張「N 個技能」的流程圖）設計開發成可安裝的多技能 Agent，並做出示範案例、使用說明書（PWA）、技術報告、跨平台安裝包、MCP 接入、GitHub 發布與程式清查 |

## agent-designer

流程：需求拆解 → 規格檔 `agent.json` → 產生外掛骨架 → 撰寫技能 → 計算與檢查腳本 → 示範案例與全流程模擬 → 使用說明書（PWA）→ 技術報告 → 跨平台安裝（Claude Code、Codex、Gemini CLI、ChatGPT、Gemini Gem）→ 設計軟體接入（MCP）→ GitHub 發布 → 清查。

附帶工具：

| 工具 | 用途 |
|---|---|
| `scripts/scaffold_agent.py` | 依規格檔產生外掛骨架：三個平台的設定檔、總控與各階段技能、檢查腳本、網頁版打包程式、MIT 授權 |
| `scripts/lint_skills.py` | 檢查技能檔的章節、引用檔案、表情符號與待填處 |
| `scripts/new_doc.py` | 產生使用說明書或技術報告的原始檔骨架（自適應版面、浮標與左側目錄、base64 圖片、四種文字配色、頁首字樣已內建） |
| `scripts/check_doc.js` | 以五種螢幕寬度檢查文件版面與體例，並檢查分頁圖標與分享預覽（需要 Node.js 與 Playwright） |
| `scripts/share_card.js` | 產生分享預覽圖：網頁用 1200×630、GitHub repo 用 1280×640 |

規格檔範例：`agent-designer/assets/agent.example.json`。

參考實作：[Interior_Design_Agent](https://github.com/CSChangtw/Interior_Design_Agent)（室內設計 15 技能）。

### 安裝

- Claude Code：把 `agent-designer` 資料夾複製到 `~/.claude/skills/`。
- Claude.ai：到技能設定上傳 `agent-designer` 資料夾的 zip（壓縮時資料夾本身要在 zip 最上層）。

使用時直接說，例如：「依附圖的 8 個技能，設計開發營造估價 Agent」。

## 授權

MIT
