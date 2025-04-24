### Thonny 外掛開發實戰：從零打造 AI 聊天助理 (以 AIChatView 為例)

**前言：為什麼要開發 Thonny 外掛？**

*   Thonny 的優點：簡潔、適合初學者、開源。
*   外掛的價值：客製化功能、整合外部工具、提升開發效率。
*   本教學目標：透過實作一個 AI 聊天外掛，掌握 Thonny 外掛開發的核心技能。
*   範例專案概觀：介紹 `AIChatView` 的主要功能，讓學習者有個初步印象。

**第一部分：打好基礎 - 環境設定與專案結構**

1.  **開發環境準備:**
    *   安裝最新版 Thonny IDE。
    *   Python 環境 (Thonny 通常自帶，或使用系統安裝的)。
    *   必要的函式庫 (`requests` - 範例專案需要)。說明如何安裝 (透過 Thonny 的套件管理器或 pip)。
2.  **Thonny 外掛的基本結構:**
    *   **資料夾結構:** 解釋為什麼建議將程式碼放在 `thonnycontrib` 子目錄下 (例如 `thonnycontrib/AIChatView/`)。
    *   **`__init__.py`:** 說明這個空檔案的作用 (標識為 Python 套件)。
    *   **`pyproject.toml` (或 `setup.py`):**
        *   用途：打包、發布、定義依賴項和元數據。
        *   **範例解析 (`pyproject.toml`)**:
            *   `[project]` 區段：名稱 (`name`)、版本 (`version`)、作者 (`authors`)、描述 (`description`)、依賴 (`dependencies` - 如 `requests`)、關鍵字 (`keywords`)、分類器 (`classifiers`)。特別強調 `Environment :: Plugins`。
            *   `[project.entry-points."thonny"]`: **核心概念** - 解釋這是 Thonny 發現外掛的主要方式。`thonny_chatbot_plugin = "thonnycontrib.AIChatView:load_plugin"` 的意義 (外掛名稱 = 模組路徑:入口函數)。
    *   **主要程式碼檔案 (`AIChatView.py`):** 存放外掛核心邏輯和 UI。

**第二部分：入口點 - 讓 Thonny 認識你的外掛 (`load_plugin`)**

1.  **`load_plugin()` 函數:**
    *   **職責:** Thonny 啟動時會呼叫這個函數來載入外掛。這是外掛與 Thonny 互動的起點。
    *   **範例解析 (`AIChatView.py` 末尾的 `load_plugin`)**:
        *   **獲取 Workbench:** `workbench = get_workbench()` - 介紹 Workbench 是 Thonny 的核心物件，提供存取 IDE 各部分功能的 API。
        *   **檢查依賴:** `try...except ImportError` - 檢查 `requests` 是否存在，提供友善提示。
        *   **註冊視圖 (`add_view`)**:
            *   `workbench.add_view(AIChatView, PLUGIN_TITLE, "w", view_id=VIEW_ID)`
            *   參數說明：要顯示的類別 (`AIChatView`)、視圖標題 (`PLUGIN_TITLE`)、初始位置 (`"w"` 代表 West/左側，其他選項如 `"s"` South/底部, `"e"` East/右側)、唯一 ID (`VIEW_ID`)。
        *   **註冊命令 (`add_command`)**:
            *   `workbench.add_command(...)`
            *   用途：在 Thonny 的選單或上下文選單中添加項目。
            *   **範例1 (主選單)**:
                *   `command_id="ai_plugin_settings"`: 命令的唯一標識。
                *   `menu_name="ai_plugin_menu"`: **關鍵！** 指定命令要放在哪個選單下。如果 `ai_plugin_menu` 不存在，Thonny 會自動建立一個名為 "AI" (通常基於第一個加入的命令標籤推斷) 的頂層選單。
                *   `command_label="Settings..."`: 顯示在選單中的文字。
                *   `handler=open_settings_dialog`: 點擊選單項時要執行的函數。
                *   `group`: 控制在選單中的排序。
            *   **範例2 (上下文選單)**:
                *   `menu_name="edit"` (編輯器) / `thonny.shell.ShellMenu` (Shell - 透過 Monkey Patching)。
                *   `command_label="🤖Explain Selection (AI Chat)"`。
                *   `handler=lambda: _trigger_explain("editor")` (使用 lambda 傳遞參數)。
        *   **執行其他初始化:** 範例中的 Monkey Patching。
        *   **日誌記錄 (`logging`)**: 強調在 `load_plugin` 和其他地方使用日誌的重要性。

**第三部分：建構介面 - 使用 Tkinter 打造視圖 (`AIChatView` Class)**

1.  **Tkinter 基礎複習 (可選):** 簡要介紹 Tkinter 的核心概念 (Widgets, Geometry Managers, Events)。
2.  **建立主視圖類 (`AIChatView`)**:
    *   **繼承:** `class AIChatView(ttk.Frame):` - 通常繼承自 `ttk.Frame` 或 `tk.Frame`。
    *   **`__init__(self, master)`**:
        *   呼叫父類建構子 `super().__init__(master)`。
        *   初始化內部變數 (`workbench`, `api_url = tk.StringVar()`, `chat_history = []`, `stream_queue = queue.Queue()`)。**強調 `tk.StringVar` 的用途：** 將變數與 Tkinter 控制項 (如 Entry, Label, Combobox) 綁定。
        *   載入設定 (`_load_settings`)。
        *   建構 UI (`_build_ui`)。
        *   設定文字樣式 (`_configure_tags`)。
        *   啟動背景任務/檢查 (`after(500, _fetch_models_async)`, `_check_stream_queue`)。
    *   **`_build_ui(self)`**:
        *   **佈局管理:** 使用 `grid` (或 `pack`) 來排列元件。`columnconfigure`, `rowconfigure` 控制縮放。
        *   **常用元件:**
            *   `ttk.Frame`: 容器。
            *   `scrolledtext.ScrolledText`: 帶滾動條的文字區域 (用於聊天顯示)。
            *   `tk.Text`: 基本文字輸入框 (用於使用者輸入)。
            *   `ttk.Button`: 按鈕 (Send, Clear)。
            *   `ttk.Label`: 標籤。
            *   **(移至 SettingsDialog)** `ttk.Entry`: 輸入框 (API URL, Key)。
            *   **(移至 SettingsDialog)** `ttk.Combobox`: 下拉選單 (Model)。
        *   **元件屬性:** `state`, `textvariable`, `command`, `wrap`, `relief`, `bd`, `padx`, `pady`, `sticky`。
    *   **`_configure_tags(self)`**:
        *   **Text Widget Tags:** Thonny 的 `ScrolledText` 和 `Text` 強大的格式化功能。
        *   `tag_configure`: 定義標籤名稱和樣式 (字體、顏色、背景、邊框、縮排)。
        *   範例：`user_role`, `assistant_role`, `code_block`, `bold`, `italic`。
        *   `tag_add`, `tag_remove`: 在文字區段上應用/移除標籤。
    *   **`destroy(self)`**:
        *   **清理工作:** 在視圖關閉時被呼叫。
        *   **範例:** 保存設定 (`_save_settings`)、更新全域狀態 (`_ai_chat_view_visible = False`)。

**第四部分：處理設定 - 保存與載入 (`SettingsDialog` 與 Workbench Options)**

1.  **Thonny 的設定機制:**
    *   `workbench.get_option(key, default_value)`: 讀取設定。
    *   `workbench.set_option(key, value)`: 儲存設定。
    *   **命名空間:** 建議使用前綴 (如 `CONFIG_PREFIX = "plugin.ai_chat."`) 避免衝突。
2.  **`_load_settings(self)` / `_save_settings(self)`**:
    *   在 `AIChatView` 中實作讀取/儲存設定的邏輯。
    *   將設定值與 `tk.StringVar` 綁定。
3.  **建立獨立的設定視窗 (`SettingsDialog`)**:
    *   **繼承:** `class SettingsDialog(tk.Toplevel):` - `Toplevel` 用於建立獨立視窗。
    *   **模態 (Modal):** `grab_set()` - 讓設定視窗保持在最前，阻止與主視窗互動，直到關閉。
    *   **UI 建構 (`_build_settings_ui`)**: 將設定相關的元件 (URL, Key, Model) 放在這裡。
    *   **與主視圖互動:**
        *   在 `__init__` 中接收主視圖實例 (`ai_view_instance`)。
        *   **共享 `tk.StringVar`:** 設定視窗中的 `Entry` 和 `Combobox` 直接使用主視圖的 `tk.StringVar` (`self.ai_view.api_url`, `self.ai_view.selected_model`)，實現雙向綁定。
        *   **呼叫主視圖方法:** "Refresh Models" 按鈕呼叫 `self.ai_view._fetch_models_async()`，"Save & Close" 按鈕呼叫 `self.ai_view._save_settings()`。
    *   **關閉視窗 (`_on_save`, `_on_cancel`, `protocol("WM_DELETE_WINDOW", ...)`):** 處理不同的關閉方式，確保設定被正確儲存或還原。

**第五部分：核心邏輯 - 事件處理與非同步任務**

1.  **事件處理:**
    *   **按鈕點擊:** `command=self._on_send_message`。
    *   **鍵盤綁定:** `user_input.bind("<Control-Return>", self._on_send_message)`。注意不同作業系統的差異 (`Command-Return` for macOS)。 `return "break"` 的作用 (阻止預設行為，如換行)。
    *   **上下文選單:** `chat_display.bind("<Button-3>", self._show_context_menu)` (Windows/Linux) 或 `<Button-2>`/`<Control-Button-1>` (macOS)。
2.  **與 AI API 互動:**
    *   **問題：** 直接在事件處理函數中呼叫 `requests.post` 會阻塞 UI，導致 Thonny 卡死。
    *   **解決方案：背景執行緒 (`threading`)**:
        *   `_fetch_models_async`, `_on_send_message` 啟動執行緒。
        *   `threading.Thread(target=..., args=..., daemon=True)`。`daemon=True` 確保主程式退出時背景執行緒也會退出。
        *   將網路請求 (`requests.get`, `requests.post`) 放在背景執行緒的目標函數中 (`_fetch_models_worker`, `_stream_chat_worker`)。
3.  **跨執行緒 UI 更新 (關鍵且易錯點):**
    *   **問題：** Tkinter 的 UI 元件只能在創建它們的主執行緒中安全地更新。直接在背景執行緒中操作 UI 會導致不可預測的錯誤或崩潰。
    *   **解決方案：佇列 (`queue`) 和輪詢 (`after`)**:
        *   **`queue.Queue`:** 建立一個執行緒安全的佇列 (`self.stream_queue`)。
        *   **背景執行緒:** 將結果或狀態更新 (模型列表、聊天區塊、錯誤訊息) `put` 到佇列中 (例如 `self.stream_queue.put({"type": "stream_chunk", "chunk": content_chunk})`)。
        *   **主執行緒 (UI 執行緒):**
            *   使用 `self.after(delay_ms, self._check_stream_queue)` 定期 (例如每 100ms) 呼叫一個檢查函數 (`_check_stream_queue`)。
            *   **`_check_stream_queue`:**
                *   使用 `self.stream_queue.get_nowait()` 非阻塞地嘗試從佇列中獲取訊息。
                *   根據訊息類型 (`message.get("type")`) 呼叫相應的 UI 更新函數 (`_update_models_dropdown`, `_append_stream_chunk`, `_add_error_message`, `_finalize_assistant_message`)。**這些更新函數運行在主執行緒中，因此是安全的。**
                *   處理 `queue.Empty` 異常。
                *   在 `finally` 區塊中再次呼叫 `self.after` 以繼續輪詢。
4.  **串流處理 (`_stream_chat_worker`, `_append_stream_chunk`)**:
    *   `requests.post(..., stream=True)`。
    *   `response.iter_lines()` 或 `response.iter_content()`。
    *   解析 SSE (Server-Sent Events) 格式 (以 `data: ` 開頭的行)。
    *   處理 `[DONE]` 標記。
    *   將每個 `content_chunk` 放入佇列。
    *   `_append_stream_chunk` 負責將小塊內容添加到 `ScrolledText` 中。
    *   `_finalize_assistant_message` 在串流結束後進行最終處理 (如重新應用 Markdown)。

**第六部分：與 Thonny 其他部分互動 (編輯器/Shell)**

1.  **觸發來源 (上下文選單):** `_trigger_explain(source_hint)` 函數。
2.  **獲取目標元件:**
    *   `workbench.get_editor_notebook().get_current_editor().get_text_widget()`: 獲取當前編輯器的文字元件。
    *   `get_shell().text`: 獲取 Shell 的文字元件。
    *   `workbench.focus_get()`: 獲取當前焦點所在的元件 (備用)。
3.  **獲取選取文字:** `widget.get(tk.SEL_FIRST, tk.SEL_LAST)`。處理 `tk.TclError` (無選取)。
4.  **呼叫 AI 視圖的方法:**
    *   `workbench.show_view(VIEW_ID)`: 確保視圖可見。
    *   `ai_view = workbench.get_view(VIEW_ID)`: 獲取視圖物件實例。
    *   `ai_view.explain_this(selected_text, source_type)`: 呼叫視圖中定義的方法，傳遞所需資料。

**第七部分：進階技巧 (範例)**

1.  **Markdown 渲染 (`_apply_markdown_tags`)**:
    *   使用正規表達式 (`re.search`) 查找 Markdown 模式 (粗體、斜體、程式碼塊)。
    *   操作 Text 元件的標籤 (`tag_add`, `delete`, `insert`) 來實現視覺效果。注意更新索引。
2.  **Monkey Patching (Shell 選單)**:
    *   **動機:** Thonny 可能沒有提供直接的方式來修改 Shell 的上下文選單。
    *   **原理:** 在執行時替換掉 Thonny 原始的 `thonny.shell.ShellMenu` 類別。
    *   **步驟:**
        *   保存原始類別 `OriginalShellMenu = thonny.shell.ShellMenu`。
        *   定義一個繼承自原始類別的 `CustomShellMenu`。
        *   覆寫需要修改的方法 (如 `add_extra_items`)，呼叫 `super().add_extra_items()` 並添加自訂項目。
        *   在 `load_plugin` 中進行替換 `thonny.shell.ShellMenu = CustomShellMenu`。
        *   **清理:** 使用 `workbench.bind("WorkbenchClose", restore_original_shell_menu, True)` 確保在 Thonny 關閉時恢復原始類別，避免影響其他外掛或 Thonny 本身。
    *   **警告:** Monkey Patching 是個強大但有風險的技術，可能因 Thonny 版本更新而失效，應謹慎使用。
3.  **上下文選單 (`_show_context_menu`, `_copy_...`)**:
    *   動態啟用/禁用選單項 (`context_menu.entryconfig(..., state=...)`) 根據當前狀態 (是否有選取、是否在程式碼區塊內)。
    *   獲取點擊位置的標籤 (`tag_names`)。
    *   實現複製功能 (`clipboard_clear`, `clipboard_append`)。

**第八部分：打包與發布**

1.  **完善 `pyproject.toml`**: 確保所有元數據正確。
2.  **建構套件:**
    *   安裝 `build`: `pip install build`。
    *   執行 `python -m build`。這會在 `dist/` 目錄下生成 `sdist` (原始碼發行版) 和 `wheel` (建構發行版)。
3.  **測試安裝:** `pip install dist/your_plugin_wheel_file.whl`。
4.  **(可選) 發布到 PyPI:**
    *   註冊 PyPI 帳號。
    *   安裝 `twine`: `pip install twine`。
    *   上傳: `twine upload dist/*`。

**結論與展望**

*   回顧學習到的關鍵概念：`load_plugin`, Workbench API, Tkinter UI, `add_view`, `add_command`, 設定管理, 背景執行緒, 佇列與 `after`, Monkey Patching。
*   鼓勵讀者：動手修改範例、嘗試開發自己的外掛。
*   提供資源：Thonny 官方文件、原始碼、開發者社群 (如果有的話)。

---
