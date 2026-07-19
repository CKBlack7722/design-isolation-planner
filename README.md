# Design Isolation Planner

這是一個可安裝的個人 Codex plugin，將既有的 `design-isolation-planner` skill 與參考資料封裝在一起。

可以把 plugin 想成「工具箱」，而 `skills/design-isolation-planner/` 是其中的工具抽屜：

```text
design-isolation-planner/
├── .codex-plugin/
│   └── plugin.json
├── skills/
│   └── design-isolation-planner/
│       ├── SKILL.md
│       ├── agents/openai.yaml
│       └── references/
│           ├── artifact-templates.md
│           ├── grill-patterns.md
│           └── quality-gates.md
└── README.md
```

## 安裝到個人 marketplace

以下命令假設目前工作目錄是本 repository 的上一層，且使用 PowerShell。

1. 將整個 plugin 複製到個人 plugin 目錄：

   ```powershell
   New-Item -ItemType Directory -Force "$HOME\plugins" | Out-Null
   Copy-Item -Recurse -Force ".\design-isolation-planner" "$HOME\plugins\"
   ```

2. 在 `$HOME\.agents\plugins\marketplace.json` 建立個人 marketplace。若檔案已存在，請保留原內容，只把下列 plugin 物件合併到既有的 `plugins` 陣列，不要覆寫其他 entries：

   ```json
   {
     "name": "personal",
     "interface": {
       "displayName": "Personal"
     },
     "plugins": [
       {
         "name": "design-isolation-planner",
         "source": {
           "source": "local",
           "path": "./plugins/design-isolation-planner"
         },
         "policy": {
           "installation": "AVAILABLE",
           "authentication": "ON_INSTALL"
         },
         "category": "Developer Tools"
       }
     ]
   }
   ```

3. 重新啟動 Codex／ChatGPT 桌面 App，在 **Plugins** 的 **Personal** 來源安裝；或在 CLI 執行：

   ```powershell
   codex plugin add design-isolation-planner@personal
   ```

4. 安裝後開啟新的 task，讓 Codex 載入新 plugin。

> 個人 marketplace 的預設路徑會被 Codex 自動發現，不需要另外執行 `codex plugin marketplace add`。

## 使用方式

明確呼叫 skill：

```text
$design-isolation-planner 請先檢查此 repository，將會員登入功能整理成可執行、可驗證的實作計畫；先不要改程式碼。
```

也可以直接描述「先規劃、釐清需求、壓力測試範圍、產生 spec/design/tasks」等需求，Codex 可依 skill 描述自動選用。

此 skill 的預設邊界是「先思考、後施工」：它會探索 repository、追問高影響問題、建立需求與設計、拆解任務並做 readiness gate；除非使用者明確切換到實作階段，否則不會修改產品程式碼。

## 本機驗證

從 `plugin-creator` skill 根目錄執行：

```powershell
python scripts\validate_plugin.py "Z:\AIWork\menber\design-isolation-planner"
```

若需要單獨驗證內含 skill：

```powershell
python ..\skill-creator\scripts\quick_validate.py "Z:\AIWork\menber\design-isolation-planner\skills\design-isolation-planner"
```
