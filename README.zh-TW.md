# RL78_G22_ISP_Boot_loader_Xmodem_app

[繁體中文](README.zh-TW.md) | [English](README.md)

R7F102GGE2DFB 的 XMODEM-CRC128 App。此專案包含自己的來源碼、設定與建置工具。

[G22 設定與實板結果](https://released.github.io/slide_boot_loader_for_RL78/xmodem-device.html#upgrade-g22-xmodem)。

配對範例：[RL78_G22_Xmodem_Transfer](https://github.com/released/RL78_G22_Xmodem_Transfer)、[RL78_G22_ISP_Boot_loader_Xmodem](https://github.com/released/RL78_G22_ISP_Boot_loader_Xmodem)。

## 板級與介面

| 項目 | 設定 |
| --- | --- |
| Clock | HOCO／CPU 32 MHz |
| 更新介面 | UART1 TX／RX P00／P01，115200 8-N-1 |
| 診斷 Log | UART0 TX／RX P12／P11，115200 8-N-1 |
| 更新 interrupt | UART1 RX vector 0x26 |
| Timer vector | 0x2E |
| Flash 實作 | RFD Type01，startup 將 Flash driver 複製至 RAM |

Vector 值為實體 byte 位址，不是 channel 編號。UART0 只傳送文字，UART TX／RX 交叉連接。須共地並確認邏輯電位。

## 映像與中斷所有權

- Boot 為 0x0000..0x1FFF（8 KiB），至少保留 512 bytes spare。
- App vectors 為 0x2000..0x20FF，metadata 為 0x2100..0x21FF（256 bytes），App code 從 0x2200 開始。
- 完整 App BIN 上限為 54 KiB，包含 vectors、metadata、padding 與四-byte CRC32。
- Code Flash erase block 為 2 KiB，最後 0x0F800..0x0FFFF 的 block 受保護。
- Boot 擁有 physical vectors：AA 選 Boot handlers，55 經 App table 轉送。一般 handler 使用 RETI，BRK 保留 RETB。

## 設定與應用程式編輯

1. 在 `app_image_config.h` 設定 version、build 與版本控制政策，保留 DEVICE_APP 及所選更新介面。
2. 在 `app_irq_handlers.h` 設定 ISR mapping。Vector 值必須對應此 MCU `iodefine.h` 與硬體手冊中的實體 byte address。
3. 新增不帶 `vect=` 的全域 interrupt handler，在 CS+ 註冊新增的 C 原始檔，並初始化與清除對應的周邊旗標。
4. 應用工作放在 `custom_func.c`。`APP_LOG_TAG` 選擇可見的 V1／V2 counter 標籤，與韌體版本分開。
5. 執行 Rebuild。Pre-build 產生 identity／vectors，post-build 在封裝前檢查已連結的 metadata、所有 App destination 與 RETI／RETB。

- App-only 建置不會重建 Boot。
- Boot 與 App 分別連結，可以使用相同的 ISR 名稱。

## Smart Configurator

從 CS+ Smart Configurator 節點開啟此工程的同名 `.scfg`。修改後執行 **Generate Code**，再 **Rebuild**，或使用下列選用的 PowerShell 入口。Xmodem 使用 UART peripherals，UART0 仍為獨立文字 Log。

- Pre-build 檢查 MCU、腳位、時脈、serial contract 與實際產生的暫存器值。
- 檢查後產生此專案的 `sc_peripheral_config.generated.h`，供 runtime 初始化。此 header 是輸出，不是手動編輯的輸入。
- 更新連線設定變更時，配對 Boot 的 `isp_transport_config.h` 以及 Boot／App／Transfer 的 SC 設定也須相容。

既有 runtime 保留 ISR、queue、mailbox、protocol 與 vector handling。設定步驟及 seven-bit I2C／SVA 換算見 [SC 流程](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow)。

## 建置與檔案

以 CS+ 與 CC-RL 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

可直接使用已安裝的 CS+／CC-RL 建置。以下為在工程根目錄透過 Windows PowerShell 執行的替代入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

- 不同 CS+ 安裝路徑可使用 `-Compiler <CubeSuite+.exe>`。韌體編寫與建置不需要 Python 或 JSON editor。
- 產生的 INC／identity 檔案為輸出，不作為設定輸入。App／Transfer wrapper 只建置各自工程。

| DefaultBuild 內的檔案 | 用途 |
| --- | --- |
| `RL78_G22_ISP_Boot_loader_Xmodem_app_update.bin` | Tool 更新映像，包含向量、metadata、code／padding 與最後 CRC32 |
| `app_build_report.html` | 與實際 BIN metadata、vectors、CRC 及 hash 綁定的瀏覽器報告 |

App HEX／合併工程映像不是 Tool 使用的更新 BIN。

## Tool 操作與協定

- App／Transfer 可透過選用的 command 0x25 提供 UART 診斷。
- Device RX errors／drops、TX timeouts 與 queue snapshot，和 Bridge counter 分開計算。
- 欄位說明見 [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics)。

1. 以燒錄器安裝 Boot，在 Tool 選擇 **UART / Xmodem > XMODEM-CRC**。
2. 載入配對 App 的更新 BIN，執行 **Discover Target**。
3. 目前為 App 時先執行 **Enter Boot**，再於有效 App 的 30-second 閒置期限內執行 **Start Device Update**。若已發現 Boot，可直接開始更新。

- Framed ISP control 先暫存 metadata，再檢查 START。
- XMODEM-CRC128 傳送資料，使用 128-byte blocks、CRC16，最後以 0x1A 補齊。
- 完整映像的 CRC32 仍須通過，才能接受 EOT 並啟動 App。EOT 僅發送一次。

- App／Transfer 的診斷 command 24 啟動 RAM CRC32 sink，不進行 Flash programming。
- Tool 核對 389 bytes，包含最後不足一個 block 的資料，並執行 PING、96-byte ECHO 與 counter 測試。
- Receiver 精確比對重複 block。診斷資料不擦寫 Flash，也不要求 reset。

- 只有有效的已安裝 App 會提供版本下限。政策啟用時，允許相同或較新的版本。
- 明確的 force 操作僅針對單次 transaction 略過版本排序。Identity、layout、最低 Boot 版本、metadata、vector 與 CRC 檢查仍然有效。

本地 [協定參考](PROTOCOL.md) 說明 byte layout 與 transport 行為。[Tool 操作與接線](https://released.github.io/slide_simple_renesas_isp_tool/xmodem.html) 提供共用流程與報告入口。

離線建置與 model 結果，不能代表電氣、實體 IRQ／Flash、動態 stack、restart 或斷電情境已通過實板驗證。

## App 計時測試映像

- 成功建置 App 後，`test_bins/auto/` 會產生以 FF 填充的測試 BIN。`test_bins/auto/index.html` 依實際 size、CRC 與 hash 列出可選映像。
- 測試集包含支援的 Flash-budget tiers 與宣告的 App capacity。小於可執行映像或大於實體 Flash 的 tier 會略過。
- `DefaultBuild/*_update.bin`、code、IRQ tables 與 release 設定保持不變。僅更新測試映像的長度、FF padding 與最後 CRC。
- 自動重建僅更新這組受管理的檔案，遇到已變更或未知的檔案時停止取代。手動 `generate_test_bins.bat` 另建一批。
- 量測時使用相符的 ISP workflow，保留 JSON／HTML operation report。

詳見 [測試映像指南](https://released.github.io/slide_boot_loader_for_RL78/#device-test-images)。

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## UART0 診斷 console

- 獨立診斷 UART0 terminal 使用 115200／8-N-1。開機宣告韌體與 console，UART1 保持為二進位通道。
- 有效的 framed ISP request／reply 會列印 sequence、command、length 與 payload，十六進位資料每行八個 bytes，以 CRLF 分隔。CRC128 data block 由獨立 stream receiver 管理，不當作 framed trace。
- UART0 z／Z 在二進位 bus 閒置，且沒有 stream、update 或 partial frame 時要求一般 MCU reset。串流期間延後按鍵動作，不要求 Tool ENTER。
- 診斷輸出有界。文字遺失會明確回報，不改變二進位 wire bytes 或 CRC 接受條件。

## 第三方元件

Renesas Flash Driver RL78 Type 01 與產生的 Renesas 元件保留原始聲明。見 [Renesas G22 支援聲明](https://www.renesas.com/en/document/tnn/notification-added-rl78g22-group-renesas-flash-driver-rl78-type-01-and-eeprom-emulation-software)。

## 角色與啟動流程

- 角色：App。
- [G22／Xmodem Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-g22-xmodem)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
