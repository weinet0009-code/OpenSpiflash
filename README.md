# SPIFlash Drop Programmer（CH32V307VCT6）

把板子插上電腦 → 出現一顆 USB 隨身碟 → 把映像檔改名為 `FLASH.BIN` 拖進去 → 韌體**攔截寫入的磁區，邊收邊抹除、邊寫入**外接的 SPI NOR Flash → 完成後隨身碟裡出現 `STATUS.TXT` 報告結果。

隨身碟是 **MCU 用程式模擬出來的虛擬 FAT 檔案系統**，板上沒有真正的儲存空間；不需要驅動或上位機軟體，Windows / macOS / Linux 都能拖放（標準 USB Mass Storage Class）。

---

## 目錄

1. [材料清單（BOM）](#1-材料清單bom)
2. [線路設計](#2-線路設計)
3. [系統架構：虛擬檔案系統攔截法](#3-系統架構虛擬檔案系統攔截法)
4. [常見的坑與對策](#4-常見的坑與對策)
5. [程式開發階段規劃](#5-程式開發階段規劃)
6. [使用方式](#6-使用方式)
7. [專案目錄結構（規劃）](#7-專案目錄結構規劃)
8. [待確認事項](#8-待確認事項)

---

## 1. 材料清單（BOM）

### 1.1 主要元件

| # | 元件 | 型號 / 規格 | 封裝 | 數量 | 用途 |
|---|------|-------------|------|------|------|
| U1 | MCU | **CH32V307VCT6**（RISC-V V4F，144 MHz，內建 USB2.0 HS PHY；Option Byte 設為 192 KB Flash / 128 KB SRAM） | LQFP-100 | 1 | 主控 |
| U2 | 3.3 V LDO | ME6211C33M5G 或 AMS1117-3.3（≥500 mA） | SOT-23-5 / SOT-223 | 1 | VBUS 5 V → 3.3 V |
| U4 | USB ESD 保護 | USBLC6-2SC6 | SOT-23-6 | 1 | D+/D− 靜電保護 |
| Q1 | P-MOSFET 負載開關 | SI2301 / AO3401 | SOT-23 | 1 | 控制目標 Flash 電源（可安全插拔晶片） |
| Y1 | 主晶振 | 8 MHz，負載電容 20 pF | 3225 / HC-49S | 1 | HSE，USB HS PHY 參考時脈 |
| Y2 | RTC 晶振（選配） | 32.768 kHz | 2012 | 1 | LSE，可不焊 |
| J1 | USB 接頭 | USB Type-C 16P（僅 USB2.0） | SMD | 1 | 連接電腦 |
| J2 | 目標晶片座 | SOIC-8 燒錄座（150/208 mil 通用）或 SOP8 測試夾 | — | 1 | 放置待燒錄 SPI Flash |
| J3 | 目標排針 | 2.54 mm 1×8 排針 | THT | 1 | 飛線燒錄板上晶片（ISP） |
| J4 | SWD 除錯口 | 2.54 mm 1×4（3V3 / SWDIO / SWCLK / GND） | THT | 1 | 接 WCH-LinkE 下載除錯 |
| J5 | UART 除錯口 | 2.54 mm 1×3（TX / RX / GND） | THT | 1 | printf log |
| SW1 | 按鍵 | 6×6 輕觸開關 | SMD | 1 | BOOT0（進 ISP） |
| SW2 | 按鍵 | 6×6 輕觸開關 | SMD | 1 | RESET |
| SW3 | 按鍵 | 6×6 輕觸開關 | SMD | 1 | 使用者鍵（解鎖寫入 / 重新掛載） |
| D1–D3 | LED | 綠 / 黃 / 紅 0603 | 0603 | 3 | 就緒、燒錄中、錯誤 |
| BZ1（選配） | 蜂鳴器 | 3.3 V 有源蜂鳴器 + S8050 | — | 1 | 完成/失敗提示音 |

> 採用虛擬檔案系統攔截法，**不需要板載暫存 Flash**（前一版的 W25Q128 已移除）。

### 1.2 被動元件

| 規格 | 數量（約） | 用途 |
|------|-----------|------|
| 100 nF 0402/0603 | 11 | 每個 VDD/VDDA 腳位、目標 Flash VCC、NRST 去耦 |
| 10 µF 0805 | 4 | LDO 輸入/輸出、3V3 主幹 |
| 1 µF 0603 | 1 | VDDA 濾波 |
| 20 pF 0603 | 2 | 8 MHz 晶振負載 |
| 12 pF 0603（選配） | 2 | 32.768 kHz 晶振負載 |
| 5.1 kΩ 0603 | 2 | Type-C CC1/CC2 下拉（讓 C-to-C 線供電） |
| 10 kΩ 0603 | 6 | NRST 上拉、BOOT0 下拉、目標 CS/WP/HOLD 上拉、MOSFET 閘極上拉 |
| 33 Ω 0603 | 3 | 目標 SPI 線串聯阻尼（SCK/MOSI/MISO） |
| 1 kΩ 0603 | 3 | LED 限流 |
| 鐵氧體磁珠 600 Ω@100 MHz 0603 | 1 | VDDA 與數位電源隔離 |

### 1.3 工具

- **WCH-LinkE**：下載與除錯
- **MounRiver Studio**（官方 IDE）或 `riscv-none-embed-gcc` + `wlink` / OpenOCD-WCH
- USB 轉 UART（看 log，可用 WCH-LinkE 內建串口）
- 測試用 SPI Flash：W25Q16 / W25Q64 / W25Q128 / W25Q256 / MX25L / GD25Q 系列

---

## 2. 線路設計

### 2.1 方塊圖

```
             USB Type-C (J1)
               │  VBUS 5V        D+/D−
          ┌────▼────┐        ┌─────▼─────┐
          │ LDO 3V3 │        │ USBLC6 ESD│
          └────┬────┘        └─────┬─────┘
               │ 3V3               │ PB6/PB7 (USBHS)
               ▼                   ▼
        ┌──────────────────────────────────┐
        │          CH32V307VCT6             │
        │  虛擬 FAT（只存在於程式與 RAM）   │
        │ SPI1 ──► 33Ω ──────► J2/J3 目標 Flash
        │ PA1  ──► Q1 ───────► 目標 Flash VCC │
        │ PC0~2 ─► LED  PC3 ◄─ SW3           │
        │ PA9/PA10 UART   PA13/PA14 SWD      │
        └──────────────────────────────────┘
```

### 2.2 MCU 腳位配置

| 功能 | MCU 腳位 | 說明 |
|------|---------|------|
| USB HS D− | **PB6** (USBHS_DM) | 經 USBLC6 到 Type-C D−（A7/B7 並聯） |
| USB HS D+ | **PB7** (USBHS_DP) | 經 USBLC6 到 Type-C D+（A6/B6 並聯） |
| （備用）USB FS D−/D+ | PA11 / PA12 | 改走 USB FS（12 Mbps）時用，預設不接 |
| 目標 SPI SCK | **PA5** (SPI1_SCK) | 串 33 Ω |
| 目標 SPI MISO | **PA6** (SPI1_MISO) | 串 33 Ω |
| 目標 SPI MOSI | **PA7** (SPI1_MOSI) | 串 33 Ω |
| 目標 CS# | **PA4** (GPIO) | 10 kΩ 上拉，軟體控制 |
| 目標 WP# / IO2 | **PA2** (GPIO) | 10 kΩ 上拉；預留 Quad 模式 |
| 目標 HOLD# / IO3 | **PA3** (GPIO) | 10 kΩ 上拉；預留 Quad 模式 |
| 目標電源開關 | **PA1** | 低電位 = 開啟（驅動 Q1 閘極，閘極 10 kΩ 上拉到 3V3） |
| LED 綠 / 黃 / 紅 | PC0 / PC1 / PC2 | 經 1 kΩ，高電位亮 |
| 使用者按鍵 SW3 | PC3 | 內部上拉，按下接地 |
| 蜂鳴器（選配） | PC4 | 經 S8050 驅動 |
| UART TX / RX | PA9 / PA10 (USART1) | 115200 8N1 debug log |
| SWDIO / SWCLK | PA13 / PA14 | 接 J4 |
| HSE | OSC_IN / OSC_OUT | 8 MHz + 2×20 pF |
| LSE（選配） | PC14 / PC15 | 32.768 kHz |
| BOOT0 | BOOT0 | 10 kΩ 下拉；SW1 按下接 3V3 進入系統 ISP |
| NRST | NRST | 10 kΩ 上拉 + 100 nF 到地 + SW2 到地 |

### 2.3 電源電路

- Type-C VBUS →（可加 500 mA 自恢復保險絲）→ LDO，輸入端 10 µF。
- LDO 輸出 3V3 → 10 µF + 每個 VDD 腳 100 nF（貼近腳位）。
- VDDA：3V3 經磁珠 → VDDA，接 1 µF + 100 nF；VREF+ 接 VDDA。
- Type-C CC1、CC2 各以 5.1 kΩ 接地（Sink）。

### 2.4 USB 電路

- 使用 CH32V307 **內建 USB2.0 High-Speed PHY**（PB6/PB7，480 Mbps）。邊收邊寫時，USB 速度遠高於 Flash 寫入速度，瓶頸在目標晶片的抹除/寫入。
- D+/D− 走 90 Ω 差動對、等長、短，下方完整地平面，不打過孔。
- USBLC6-2SC6 靠近接頭。

### 2.5 目標 SPI Flash 介面（J2 燒錄座 / J3 排針）

| Flash 腳位 | 名稱 | 接到 |
|-----------|------|------|
| 1 | CS# | PA4（10 kΩ 上拉） |
| 2 | DO (IO1) | 33 Ω → PA6 MISO |
| 3 | WP# (IO2) | PA2（10 kΩ 上拉） |
| 4 | GND | GND |
| 5 | DI (IO0) | 33 Ω → PA7 MOSI |
| 6 | CLK | 33 Ω → PA5 SCK |
| 7 | HOLD# / RESET# (IO3) | PA3（10 kΩ 上拉） |
| 8 | VCC | 3V3 經 Q1 開關，100 nF 去耦 |

J3 排針順序：`3V3_SW, CS, MISO, WP, GND, MOSI, SCK, HOLD`，可接 SOP8 夾子做在板燒錄。

> ⚠️ v1 只支援 **3.3 V** Flash；1.8 V 晶片需電平轉換（TXS0108E）與 1.8 V LDO，列為 v2。
> ⚠️ 在板燒錄時，需讓目標板主控保持 Reset 或斷電，避免搶 SPI 匯流排。

### 2.6 PCB 佈局重點

- 雙層板即可；USB 差動對與晶振區保持完整地平面。
- 8 MHz 晶振緊貼 MCU；SPI 串聯電阻靠近 MCU 端。
- 燒錄座放板邊；LED 與按鍵放在顯眼處。

---

## 3. 系統架構：虛擬檔案系統攔截法

### 3.1 概念

MCU 對電腦回報一顆 **128 MB 的 FAT16 磁碟**，但實際上：

| 區域 | 誰提供資料 | 存在哪裡 |
|------|-----------|---------|
| Boot Sector（MBR/BPB） | 程式即時產生 | Flash 常數 |
| FAT 表 | 程式產生 + 攔截主機寫入 | RAM 影子表（只追蹤用到的部分） |
| 根目錄 | 程式產生虛擬檔 + 攔截主機寫入 | RAM（512 項 × 32 B = 16 KB） |
| 資料區 | 讀：對應到目標 Flash 或虛擬檔內容；寫：**攔截並直接燒入目標 Flash** | 目標 SPI Flash |

宣告容量（128 MB）大於實體空間是刻意的：電腦才能把 16 MB / 32 MB 的映像檔拖進來。未被使用的區域讀取時回傳 0x00，寫入則丟棄。

### 3.2 虛擬磁碟配置

- FAT16、每簇 **4 KB**（8 × 512 B 磁區），資料區起點對齊 4 KB → **一簇正好對應 SPI Flash 一個 4 KB 抹除區塊**，簡化抹除邏輯。
- 128 MB / 4 KB ≈ 32 K 簇；可燒錄映像上限約 **64 MB**（需留空間給 `CURRENT.BIN` 與系統雜檔，見 3.4）。
- 磁碟標籤：`SPIFLASH`。

開機時根目錄預先放好的虛擬檔：

| 檔案 | 內容 | 用途 |
|------|------|------|
| `INFO.TXT` | 韌體版本、偵測到的晶片型號、容量、JEDEC ID | 確認晶片有接好 |
| `CURRENT.BIN` | **目標晶片目前的完整內容**（讀取時即時從 SPI Flash 讀出） | 直接複製出來 = 備份 / Dump |
| `STATUS.TXT` | 上次燒錄結果 | 燒錄完成後更新 |

### 3.3 寫入攔截與觸發

韌體依序判斷每一筆 SCSI WRITE10：

1. **寫到 FAT / 根目錄區** → 更新 RAM 影子表，解析出新檔名、起始簇、檔案大小。
2. **寫到資料區** → 依下列規則判斷是不是要燒錄的資料：
   - 該簇已屬於某個 **非目標檔**（`._*`、`.DS_Store`、`System Volume Information`、`.fseventsd`、`.Spotlight-V100`、`*.TXT` 等）→ 丟棄。
   - 開頭是 **UF2 魔術字**（`0x0A324655` + `0x9E5D5157`）→ UF2 模式，依區塊內位址直接寫入（最穩定）。
   - 開頭是 macOS AppleDouble 魔術字 `0x00051607` → 丟棄。
   - 其餘寫入未知簇的資料 → 視為 `FLASH.BIN` 候選資料，**以「候選檔起始簇」換算目標位址**後，交給燒錄引擎。
3. 目錄項出現 `FLASH.BIN`（或 `*.UF2`）後，確認它的起始簇與候選資料一致、簇鏈連續；不一致則標記錯誤（見 4.2）。

### 3.4 兩種寫入策略

| 條件 | 策略 | 流程 |
|------|------|------|
| 檔案 ≤ 64 KB（RAM 緩衝上限） | **先收齊再寫** | 收進 RAM → 目錄項確認檔名與大小 → 計算 CRC32 → 抹除 → 寫入 → 回讀校驗 |
| 檔案 > 64 KB（一般 SPI Flash 映像） | **邊收邊寫** | 每收到一簇（4 KB）：首個磁區到達時抹除該 4 KB 區塊 → 湊滿 4 KB 後以 256 B 頁寫入 → 同時累計 CRC32 |

邊收邊寫的細節：

- **雙緩衝**：2 × 4 KB 環形緩衝，USB 收一塊、SPI 寫另一塊；緩衝滿時對主機 NAK，讓主機自動等待（不會掉資料）。
- **寫入點陣圖**：每個 4 KB 區塊 1 bit（64 MB / 4 KB = 16 K bit = 2 KB RAM），記錄哪些區塊已寫，用來判斷「是否收齊」與處理重寫。
- **主機重寫同一磁區**：若該區塊已寫完，做「讀-改-抹-寫」。
- **讀回一致性**：主機若回讀 `FLASH.BIN` 的資料區，直接從目標 Flash 讀出，避免電腦快取看到不一致內容。
- **超出晶片容量**：換算位址 ≥ 晶片容量 → 立即停止並報錯。

### 3.5 完成判斷與結果回報

```
收到資料 ─► 目錄項 FLASH.BIN 的大小已更新
         ─► 點陣圖涵蓋 0 ~ 檔案大小 的所有區塊
         ─► 連續 500 ms 沒有新的寫入（主機 flush 完 FAT）
               │
               ▼
        回讀目標 Flash 計算 CRC32，與接收時累計的 CRC32 比對
               │
               ▼
        更新 STATUS.TXT（虛擬檔）、LED / 蜂鳴器
               │
               ▼
        回報 SCSI UNIT ATTENTION（Sense 06/28/00「媒體已變更」）
        → 電腦重新讀取目錄，看到 STATUS.TXT 與新的 CURRENT.BIN
        （FLASH.BIN 從虛擬目錄移除，下一次拖放從乾淨狀態開始）
```

`STATUS.TXT` 範例：

```
Status   : OK
Chip     : Winbond W25Q64JV (JEDEC EF 40 17), 8 MB
File     : FLASH.BIN, 8,388,608 bytes (stream mode)
Erase    : 2048 x 4 KB
Verify   : PASS  CRC32=0x3A5F91C2
Time     : 23.8 s
Firmware : v0.1.0
```

### 3.6 支援的檔案與觸發規則

| 拖入的檔案 | 動作 |
|-----------|------|
| `FLASH.BIN` | 從位址 0 開始燒錄 raw 映像 |
| `*.UF2` | 依 UF2 區塊內的位址燒錄（不受作業系統寫入順序影響，最穩） |
| `ERASE.REQ`（空檔） | 整顆抹除 |
| 從磁碟複製出 `CURRENT.BIN` | 讀出整顆晶片（不需任何觸發） |

### 3.7 LED 狀態

| 狀態 | 綠 | 黃 | 紅 |
|------|----|----|----|
| 已連 USB、偵測到晶片 | 亮 | — | — |
| 未偵測到晶片 | 慢閃 | — | — |
| 接收 / 燒錄中 | 亮 | 閃爍 | — |
| 成功 | 亮 | — | —（蜂鳴 1 聲） |
| 失敗 | — | — | 亮（蜂鳴 3 聲） |

---

## 4. 常見的坑與對策

### 4.1 作業系統自動寫入雜檔

- Windows：`System Volume Information`、索引檔；macOS：`._*`、`.DS_Store`、`.fseventsd`、`.Spotlight-V100`、`.Trashes`。
- 對策：只認 `FLASH.BIN` / `*.UF2`；已知雜檔名稱的簇與 AppleDouble 魔術字一律丟棄。
- 預先在虛擬根目錄放 `.metadata_never_index`、`.Trashes`（唯讀），減少 macOS 索引寫入。

### 4.2 寫入順序不確定（raw .bin 最大風險）

主機可能先寫資料、最後才寫目錄項，韌體在收資料時還不確定它是不是 `FLASH.BIN`。

- 對策 1：以「第一個寫入未知簇」的位置作為候選起點，空白虛擬磁碟上主流作業系統會配置連續簇，因此換算位址可靠。
- 對策 2：目錄項到齊後驗證起始簇與連續性；不符就標記失敗、要求重新拖放（並在 `STATUS.TXT` 說明）。
- 對策 3：需要絕對可靠時改用 **UF2**（每 512 B 區塊自帶目標位址與魔術字，順序無關），以 `uf2conv.py` 轉檔。
- 安全選項（預設關閉）：`CONFIG.INI` 可開啟「寫入鎖」，必須先按 SW3 解鎖才會抹除目標晶片，避免誤拖檔案把晶片寫壞。

### 4.3 「寫入完成」的時機

- 檔案總管顯示複製完成時，主機可能還在 flush 快取或更新 FAT。
- 對策：「大小已知 + 點陣圖收齊 + 500 ms 閒置」三條件同時成立才收尾；LED 與 `STATUS.TXT` 讓使用者明確知道結果。
- 提醒使用者：macOS / Linux 建議拖完後「退出」磁碟，或等黃燈熄滅。

### 4.4 容量上限

- 宣告容量必須大於最大映像檔；本設計宣告 128 MB，可燒 64 MB 以下映像，涵蓋 W25Q512 以下所有常見晶片。
- 晶片 > 16 MB 時，SPI 驅動自動切換 **4-byte 位址模式**（`0xB7` 或 `0x12/0x21` 指令）。

### 4.5 Windows 快取

- Windows 會快取目錄與 FAT，韌體自行修改目錄（例如更新 `STATUS.TXT`）後，一定要發 **UNIT ATTENTION**，否則電腦看不到新內容。
- `TEST UNIT READY` 在燒錄收尾期間回報 NOT READY，避免主機同時寫入。

---

## 5. 程式開發階段規劃

| 階段 | 目標 | 內容 | 完成標準 |
|------|------|------|---------|
| **P0 開發環境** | 能編譯、下載、除錯 | MounRiver Studio / GCC 工具鏈、WCH-LinkE、CH32V307 工程範本、Option Byte 設 128 KB RAM、Git 初始化 | 範例程式能下載並單步除錯 |
| **P1 板子點亮** | 基本週邊 | 144 MHz 時脈（HSE 8 MHz + PLL）、GPIO、LED、按鍵、USART1 printf、SysTick | LED 閃、UART 有 log |
| **P2 SPI Flash 驅動** | 通用 25 系列操作 | SPI1 + DMA；`0x9F` JEDEC ID、`0x5A` SFDP、`0x03/0x0B` 讀、`0x06` 寫入致能、`0x02` 頁寫、`0x20/0x52/0xD8/0xC7` 抹除、`0x05` 輪詢；4-byte 位址；解除 BP 寫保護；晶片表 + SFDP 自動判斷容量；目標電源控制 | 能讀 ID、整顆讀寫抹 W25Q64，資料一致 |
| **P3 USB MSC 骨架** | 電腦看到磁碟 | USBHS + Bulk-Only Transport + SCSI（INQUIRY、READ CAPACITY(10)、READ10、WRITE10、MODE SENSE(6/10)、TEST UNIT READY、REQUEST SENSE、PREVENT ALLOW MEDIUM REMOVAL、START STOP UNIT）；先用 RAM 小磁碟測試 | 三平台都能掛載並讀寫小檔 |
| **P4 虛擬 FAT16** | 動態產生檔案系統 | 即時產生 Boot Sector、FAT、根目錄；虛擬檔 `INFO.TXT`、`CURRENT.BIN`（讀取對應目標 Flash）、`STATUS.TXT`；FAT/目錄寫入的 RAM 影子表與解析 | 能看到虛擬檔、複製出 `CURRENT.BIN` 與晶片內容一致 |
| **P5 寫入攔截** | 分辨資料來源 | 簇擁有者判斷、雜檔過濾（檔名 + 魔術字）、候選檔起始簇追蹤、目錄項驗證、寫入點陣圖；先只記 log 不寫晶片 | 三平台拖入檔案，log 正確標出哪些磁區屬於 `FLASH.BIN` |
| **P6 燒錄引擎** | 核心功能 | 小檔 RAM 模式、大檔串流模式（雙緩衝 + NAK 流控）、逐 4 KB 抹除、頁寫入、讀-改-寫、超容量檢查、CRC32 累計與回讀校驗、寫入鎖 | 8 MB / 16 MB / 32 MB 映像燒錄成功並校驗通過 |
| **P7 完成判斷與回報** | 使用者看得到結果 | 三條件收尾、`STATUS.TXT`、UNIT ATTENTION 重新掛載、LED / 蜂鳴器狀態機 | 拖完後幾秒內電腦自動顯示結果 |
| **P8 UF2 與進階** | 穩定與方便 | UF2 解析（族 ID 自訂）、`ERASE.REQ`、`CONFIG.INI`（起始位址、SPI 時脈、寫入鎖、是否校驗）、Quad 讀取加速 `CURRENT.BIN` | 各功能測試通過 |
| **P9 測試與發布** | 可交付 | Win10/11、macOS、Ubuntu 拖放測試；多品牌晶片（Winbond/Macronix/GigaDevice/XMC/ISSI）；中途拔線、拔晶片、檔案大於晶片；看門狗；USB ISP 升級說明 | 測試清單全過，打 v1.0 tag |

### 建議里程碑

- **M1**（P0–P2）：板子活了，UART 指令可操作目標 Flash
- **M2**（P3–P4）：出現虛擬隨身碟，可讀出晶片（`CURRENT.BIN`）
- **M3**（P5–P7）：拖放 `FLASH.BIN` 即燒錄，MVP 完成
- **M4**（P8–P9）：UF2、設定檔、全平台驗證，v1.0

---

## 6. 使用方式

1. 目標 SPI Flash 放入燒錄座（注意第 1 腳方向），或用 SOP8 夾子夾在板晶片。
2. USB 連接電腦，出現 `SPIFLASH` 磁碟；打開 `INFO.TXT` 確認晶片型號。
3. （可選）先把 `CURRENT.BIN` 複製到電腦備份原始內容。
4. 映像檔改名為 `FLASH.BIN`（或拖入 `.uf2`）拖進磁碟根目錄。
5. 黃燈閃爍 = 燒錄中；完成後磁碟會自動刷新。
6. 打開 `STATUS.TXT` 看結果；綠燈 + 一聲成功，紅燈 + 三聲失敗。

---

## 7. 專案目錄結構（規劃）

```
spiflash/
├── README.md
├── hardware/            # 原理圖、PCB、BOM
├── firmware/
│   ├── Core/            # main.c、時脈、中斷
│   ├── Drivers/         # WCH 官方 Peripheral 函式庫
│   ├── App/
│   │   ├── spi_flash.c  # 25 系列驅動 + 晶片表 + SFDP
│   │   ├── usb_msc.c    # USBHS + BOT/SCSI
│   │   ├── vfat.c       # 虛擬 FAT16：產生 BPB/FAT/目錄、影子表
│   │   ├── intercept.c  # 寫入攔截、雜檔過濾、候選檔追蹤、點陣圖
│   │   ├── uf2.c        # UF2 區塊解析
│   │   ├── programmer.c # 抹除/寫入/CRC/校驗、雙緩衝
│   │   └── ui.c         # LED、按鍵、蜂鳴器
├── docs/                # 測試紀錄、晶片相容表、各 OS 寫入順序紀錄
└── tools/               # uf2conv 參數、產生測試映像、CRC 比對腳本
```

---

## 8. 待確認事項

- [ ] 觸發檔名是否用 `FLASH.BIN`（或改成 `firmware.bin` 等）
- [x] 寫入鎖：v1 預設關閉（可由 `CONFIG.INI` 開啟）
- [ ] 是否需要 1.8 V 晶片支援
- [ ] 主要情境：燒錄座取放，或夾子在板燒錄
- [ ] PCB 工具（KiCad / 嘉立創 EDA）
