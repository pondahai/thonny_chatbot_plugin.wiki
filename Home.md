# 住在Thonny裡面的程式設計小幫手

## 使用gemini-2.5-pro
## vibe coding過程(第一次)
1. 一開始僅僅只是跟AI說 需要一個thonny外掛 內容是AI對話程式 

```
我們來創建一個thonny的外掛程式 功能是AI聊天介面 其中必須要能由使用者在介面上設定API網址 API金鑰 模型選擇下拉選單(內容來自AI API的/v1/models取得清單) 使用 /v1/chat/completion端點進行對話 使用流式回應接收 對話歷史可編輯 對話內容使用marked 修飾內容 CODE區塊可以被複製 對話內容可以被複製makrdown或是TXT
匯入的檔案 是目前測試可用的外掛程式 會在view選單中新增一個選項 並且顯示/關閉一個View
請參考這個可運作的架構程式碼 去生成本次的程式
```
2. 有先去thonny github找外掛範例 然後確認會動之後 再把程式碼連同提示詞 一起給他生成
3. 但是一直都沒有動作發生(選單沒有選項
4. 後來反覆確認 資料夾名稱 檔案名稱 確認是資料夾名稱必須是thonnycontrib
5. 然後是觀察 frontend.log(因為github上面說外掛屬於frontend 發現requests庫沒有安裝
6. 原來外掛屬於獨立的環境 必須在tools -> Manage Plugins中另外安裝庫
7. 然後就是幾個細微的錯誤 排除後就通了

## 後來要第二次時就翻車了
想說就依樣畫葫蘆 結果就翻車了
gemini第二次無法產生正確的程式碼
卡在thonny ui的定位方式是"東南西北"不是"上下左右"

## 接著嘗試不同方法後確認步驟
穩定的方法步驟如下
1. 給提示的同時 也要給thonny的相關源碼
2. 先確認AI能復頌需求
3. 確定ui能出現
4. 當ui確定都出現了 可以請它重現提示詞 然後另開討論串
5. ui確立之後 一些名詞定義也都確立了 這樣溝通才會順暢 ai在重建提示詞時會把名詞帶進去
6. 這時候會剩下小問題 善用logger 讓程式的訊息出現在thonny的log檔案裡 ai有時候會僅用print語句 這些不會出現在log
7. 這個thonny外掛有個奇特的地方 因為shell(互動環境)中的右鍵選單並沒有放出API 因此必須使用"猴子補丁"

## 關於thonny相關的源碼
是經過反覆交談之後 得知AI必須要參照的原碼項目有哪些 一個一個找出來 在交談之中上傳給AI  
後來的全新對話 就一次性把完整提示詞與相關源碼都上傳
```
config_ui.py.txt
editors.py.txt
shell.py.txt
ui_utils.py.txt
workbench.py.txt
Plugins.md.txt
```

## 關於thonnycontrib資料夾動作原理
如果要把外掛用資料夾包起來
那麼就要在`__init__.py`中註記一行就好
```
from .檔名(無附檔名) import load_plugin
```
這樣thonny才會載入這個外掛
資料夾結構如下
```
│   └── thonnycontrib/
│       └── ai_helper/           <-- 您的外掛包目錄
│           ├── __init__.py      <-- 內容: from .ai_helper import load_plugin
│           └── ai_helper.py     <-- 您的主外掛程式碼
```

## 如何在pypl發布
因為thonny外掛也是一套python程式庫 也是透過pypl進行發布  
因此我們也可以把這個外掛放在網路上發布  
AI會給指示 有錯誤不要怕 再把問題丟回去AI問就好  
:warning:注意:  
本地測試無法用pip方式安裝 要在thonny的外掛管理頁面中選擇tar檔安裝  
詳情見AI對話紀錄  
https://drive.google.com/file/d/1-TP0tzmnqChTtPpuVB6t-uhbt6bf5iRN/view?usp=sharing, https://aistudio.google.com/app/prompts?state=%7B%22ids%22:%5B%221G3_XjfvqBf4VhHN54aCPpHfK8vup-WUk%22%5D,%22action%22:%22open%22,%22userId%22:%22104110992064680989478%22,%22resourceKeys%22:%7B%7D%7D&usp=sharing, https://drive.google.com/file/d/1T4UI4pO4zG5NUQAsuKks0gPFvL-wV_N5/view?usp=sharing, https://drive.google.com/file/d/1agF5bvEd4bheFXRDNLuRIyJZz6t0Gwzc/view?usp=sharing, https://drive.google.com/file/d/1lcNEcVlScyfrL_cPW2NFOZAuvwhEgApa/view?usp=sharing, https://drive.google.com/file/d/1pt5f6N5nn5oJ1VBQbS8yz8vMxTw-eqpM/view?usp=sharing, https://drive.google.com/file/d/1x1tAaWfVa7_5WfQN85mGjU2vmWL05lH7/view?usp=sharing

### 發布打包的資料夾檔案結構
```
your-plugin-repository/
├── src/
│   └── thonnycontrib/
│       └── ai_helper/           <-- 您的外掛包目錄
│           ├── __init__.py      <-- 內容: from .ai_helper import load_plugin
│           └── ai_helper.py     <-- 您的主外掛程式碼
├── pyproject.toml               <-- 打包設定檔 (重要!)
├── README.md                    <-- 專案說明
└── LICENSE                      <-- 授權文件 (例如 MIT)
```
## 第二次AI對話的大綱如下：
好的，這就為您整理一下我們這次開發 Thonny AI 助手外掛的討論大綱：

**專案：Thonny AI 助手外掛 (`ai_assistant.py`)**

**I. 專案目標與初始需求定義**

*   **核心目標：** 開發一個整合在 Thonny IDE 中的 AI 程式設計助手。
*   **主要元件：**
    *   **`AIAssistantView` (AI 助手視圖):**
        *   可停靠視圖 (初始位置 'w')。
        *   包含：對話顯示區 (`ScrolledText`, 唯讀)、使用者輸入框 (`ttk.Entry`)、傳送按鈕 (`ttk.Button`)、清除按鈕 (`ttk.Button`)。
        *   **Markdown 渲染：** 對話區需解析和顯示 Markdown (標題、粗體、斜體、清單、行內程式碼)。
        *   **程式碼區塊處理：** 包含「複製」和「插入至編輯器」按鈕。
        *   **流式 API 接收，非流式 UI 更新：** 後端接收流式回應，但 UI 在接收完整回應後統一渲染。
        *   **歷史記錄：** 載入/儲存對話歷史到 JSON 檔案。
        *   基礎右鍵選單 (`ui_utils.TextMenu`)。
    *   **後端 API 整合：**
        *   使用 OpenAI 相容介面 (`/v1/chat/completions` - stream=True, `/v1/models`)。
        *   背景執行緒處理 API 請求。
        *   主執行緒安全更新 UI (透過 `queue` 和 `after`)。
    *   **`AIAssistantConfigPage` (設定頁面):**
        *   新增 "AI Assistant" 分頁到 Thonny 選項。
        *   **強制要求：** 必須**手動**使用 `tkinter.ttk` 元件建立 UI (非 Thonny 輔助函式)。
        *   包含：API URL (Entry), API Key (Entry, `show="*"`), 模型選擇 (`ttk.Combobox`, readonly)。
        *   「獲取模型」按鈕 (非同步獲取並更新 Combobox)。
        *   使用 Tooltip。
        *   透過 Thonny 選項 API (`get/set_option`, `get_variable`) 處理設定。
        *   實現 `apply(self, changed_options: list)` 和 `cancel(self)` 方法。
    *   **編輯器與 Shell 整合：**
        *   編輯器右鍵選單新增「用 AI 助手解釋」 (選取文字時啟用)。
        *   Shell 右鍵選單新增「用 AI 助手解釋」 (選取文字時啟用)。
    *   **外掛結構：**
        *   單一 `ai_assistant.py` 於 `thonnycontrib`。
        *   `load_plugin()` 入口點。
        *   處理依賴 (`requests`, `markdown-it-py`)。
        *   基礎日誌。

**II. 理解確認與初步程式碼生成**

*   我方確認理解所有詳細需求。
*   基於上述需求生成了第一版的 `ai_assistant.py` 完整程式碼。

**III. 偵錯與問題修正階段**

1.  **錯誤 1：`AttributeError: '_tkinter.tkapp' object has no attribute '_menus'`**
    *   **原因：** 在 `load_plugin` 中過早呼叫 `wb.get_menu("edit")`，此時 Workbench 的選單系統 (`_menus`) 尚未初始化。
    *   **解決：** 從 `load_plugin` 中移除 `wb.get_menu("edit")` 的呼叫，依賴 `wb.add_command` 在後續階段處理選單項目加入。
2.  **錯誤 2：`TypeError: AIAssistantConfigPage.apply() missing 1 required positional argument: 'changed_options'`**
    *   **原因：** `AIAssistantConfigPage` 中的 `apply` 方法定義缺少了 Thonny 設定框架預期傳遞的 `changed_options` 參數。
    *   **解決：** 修改 `apply` 方法定義，加入 `changed_options: list` 參數。
3.  **錯誤 3：`_queue.Empty` in `_call_api_thread`**
    *   **原因：** 背景 API 執行緒 (`_call_api_thread`) 錯誤地嘗試從用於 *傳回結果* 的 `_message_queue` 中 *讀取* 取消訊號。
    *   **解決：** 引入一個共享的布林標誌 `self._cancel_requested`，背景執行緒檢查此標誌來判斷是否取消，而不是讀取佇列。
4.  **問題 4：Shell 右鍵選單項目錯誤顯示在編輯器選單中**
    *   **原因：** 為 Shell 解釋功能添加的全局命令 (`wb.add_command` 指定 `menu_name="edit"`) 被錯誤地加入到了主 "Edit" 選單，影響了編輯器的右鍵選單。
    *   **解決：**
        *   移除為 Shell 解釋功能添加的全局 `wb.add_command`。
        *   採用**猴子補丁 (Monkey Patching)** 方式，修改 `thonny.shell.ShellMenu.add_extra_items` 方法，直接在 Shell 的右鍵選單建立過程中注入「用 AI 助手解釋」選項。

**IV. 功能增強：System Prompt 加入本地語言要求**

1.  **目標：** 讓 AI 回應時使用使用者本地的語言。
2.  **嘗試 1：使用 `thonny.languages.BASE_LANGUAGE_CODE`**
    *   **問題：** 發現此變數不會在使用者更改 Thonny 介面語言後動態更新（需要重啟）。
3.  **嘗試 2：使用 `get_workbench().get_option("general.language")`**
    *   **問題：** 在背景執行緒中呼叫 `get_workbench()` 返回 `None`，導致 `AttributeError`，可能是因為執行時機或執行緒上下文問題。
4.  **嘗試 3 (您的建議)：使用作業系統語系**
    *   使用 `locale.getdefaultlocale()`。
    *   **問題：** 收到 `DeprecationWarning`。
5.  **最終方案：**
    *   使用 Python 推薦的 `locale.setlocale(locale.LC_CTYPE, '')` 和 `locale.getlocale(locale.LC_CTYPE)` 來獲取作業系統預設的語言代碼。
    *   直接將獲取的語言代碼（例如 `zh_TW`, `en_US`）加入到發送給 AI 的 System Prompt 中。

**V. 總結**

*   經過多次迭代和偵錯，主要功能已完成。
*   涵蓋了 UI 建立 (包括手動 ttk)、非同步 API 呼叫、Markdown 渲染、歷史記錄、編輯器/Shell 整合（含猴子補丁）、設定管理以及針對語言提示的細化處理。
*   最終整理此討論大綱。

這個大綱應該涵蓋了我們從需求定義到最終實現的主要步驟和遇到的挑戰。