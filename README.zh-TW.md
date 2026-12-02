# pstack-tutorial

[English](README.md) | 繁體中文

[pstack](https://github.com/cursor/plugins/tree/main/pstack) 的引導式教學,做成一個 Claude Code 的 skill。有繁體中文與英文兩個版本,內容相同,裝其中一個就好。

拿你自己的專案當練習題,一次帶一課:講觀念、給一段可以直接貼上的 prompt、你自己送出任務、回來之後它去看 git 與專案的實際狀態幫你驗收,並把進度記在專案裡。

## 目錄

- [你會學到什麼](#你會學到什麼)
- [需要先有的東西](#需要先有的東西)
- [安裝](#安裝)
- [使用](#使用)
- [教學流程](#教學流程)
- [設計上的幾個決定](#設計上的幾個決定)
- [檔案](#檔案)
- [參考資料](#參考資料)
- [致謝](#致謝)
- [作者](#作者)
- [授權](#授權)

## 你會學到什麼

| 課 | 主題 | 用到的 pstack skill |
| --- | --- | --- |
| 0 | pstack 是什麼:寫目標與檢查,不寫步驟 | |
| 1 | 設定模型與預算 | `setup-pstack` |
| 2 | 第一個任務:用原型做決定 | `poteto-mode`(Prototype playbook) |
| 3 | 先定形狀再寫程式 | `architect`、`interrogate` |
| 4 | 做出第一個功能 | `poteto-mode`(Feature playbook) |
| 5 | 驗證與開 PR | `create-verification-skill`、`poteto-mode` |
| 6 | 讀懂已經寫好的程式 | `how`、`why`、`teach` |
| 7 | 用一句話導正方向 | principle 的名稱 |
| 8 | 讓它自己跑一段時間 | `show-me-your-work`(Autonomous run playbook) |
| 9 | 把它變成你的 | `reflect`、`correct`、`automate-me` |

## 需要先有的東西

- [Claude Code](https://claude.com/claude-code)。
- 一個 git repo。空的也可以,第 2 課會從決定技術架構開始。
- pstack。在 Claude Code 裡輸入:

  ```text
  /plugin marketplace add cursor/plugins
  /plugin install pstack@cursor-plugins
  ```

  裝好後開一個新的 session。pstack 的指令會帶 `pstack:` 前綴,例如 `/pstack:poteto-mode`。

## 安裝

教學本身是一個資料夾,複製到 Claude Code 找得到 skill 的地方就好。

只裝在一個專案(建議,進度也記在這個專案裡)。在你的專案根目錄執行:

```bash
git clone https://github.com/tingwei161803/pstack-tutorial.git /tmp/pstack-tutorial
mkdir -p .claude/skills
cp -R /tmp/pstack-tutorial/skills/zh-TW/pstack-tutorial .claude/skills/
rm -rf /tmp/pstack-tutorial
```

裝給自己所有的專案:

```bash
git clone https://github.com/tingwei161803/pstack-tutorial.git /tmp/pstack-tutorial
mkdir -p ~/.claude/skills
cp -R /tmp/pstack-tutorial/skills/zh-TW/pstack-tutorial ~/.claude/skills/
rm -rf /tmp/pstack-tutorial
```

裝好後開新的 session,輸入 `/` 應該看得到 `pstack-tutorial`。

要裝英文版,把路徑裡的 `zh-TW` 換成 `en`。兩個版本的 skill 名稱相同,同一個地方只能裝一個。

更新時重做一次上面的步驟,會覆蓋 `SKILL.md` 與 `lessons.md`。進度檔在你的專案裡,不受影響。

## 使用

| 輸入 | 行為 |
| --- | --- |
| `/pstack-tutorial` | 開始或接續。有進行中的課就先驗收,否則開始下一課 |
| `/pstack-tutorial status` | 列出每一課的狀態與下一步 |
| `/pstack-tutorial <課號>` | 跳到那一課 |
| `/pstack-tutorial reset` | 確認後清空進度 |

每一課的節奏都一樣:

1. 在「教學對話」輸入 `/pstack-tutorial`,讀它講的觀念,複製它給的 prompt。
2. 開一個**新的對話**貼上 prompt,讓 pstack 去做。任務會開 subagent、花 token,所以由你決定什麼時候送出。
3. 做完回到教學對話,再輸入一次 `/pstack-tutorial`。它會自己去看分支、commit、PR 來驗收,通過就進下一課。

進度記在專案的 `.claude/pstack-tutorial.md`,所以隔幾天回來、換一個 session 都接得上。

## 教學流程

一課的循環:

```mermaid
flowchart LR
    A["輸入 /pstack-tutorial"] --> B{"有進行中<br/>的課?"}
    B -- 沒有 --> C["開始下一課"]
    C --> D["講解觀念,<br/>給可貼上的 prompt"]
    D --> F["你在新的對話<br/>送出 prompt"]
    F --> G["pstack<br/>執行任務"]
    G --> A
    B -- 有 --> H["驗收:檢查 git、PR、<br/>檔案與對話紀錄"]
    H --> I{"完成條件<br/>滿足?"}
    I -- 是 --> J["標成完成,<br/>記一行心得"]
    J --> K{"還有<br/>下一課?"}
    K -- 有 --> C
    K -- 沒有 --> L["列出用過與<br/>沒用過的 skill"]
    I -- 否 --> M["說明差在哪,<br/>給下一步的 prompt"]
    M --> F

    classDef you fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    classDef coach fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    classDef pstack fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    classDef ask fill:#fef9c3,stroke:#ca8a04,stroke-width:2px,color:#713f12
    classDef good fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef bad fill:#fee2e2,stroke:#dc2626,stroke-width:2px,color:#7f1d1d
    class A,F you
    class C,D,H coach
    class G pstack
    class B,I,K ask
    class J,L good
    class M bad
```

藍色是你做的事,紫色是教學做的事,橘色是 pstack,黃色是判斷。

十課的路線:

```mermaid
flowchart LR
    subgraph S1["起步"]
        direction TB
        L0["0 目標與檢查"] --> L1["1 模型與預算"]
    end
    subgraph S2["做出東西"]
        direction TB
        L2["2 用原型做決定"] --> L3["3 先定形狀"] --> L4["4 第一個功能"] --> L5["5 驗證與開 PR"]
    end
    subgraph S3["掌握它"]
        direction TB
        L6["6 讀懂程式"] --> L7["7 一句話導正"]
    end
    subgraph S4["放手與客製"]
        direction TB
        L8["8 讓它自己跑<br/>(要先完成第 5 課)"] --> L9["9 變成你的"]
    end
    S1 --> S2 --> S3 --> S4

    classDef c1 fill:#dbeafe,stroke:#2563eb,stroke-width:2px,color:#1e3a8a
    classDef c2 fill:#dcfce7,stroke:#16a34a,stroke-width:2px,color:#14532d
    classDef c3 fill:#ede9fe,stroke:#7c3aed,stroke-width:2px,color:#4c1d95
    classDef c4 fill:#ffedd5,stroke:#ea580c,stroke-width:2px,color:#7c2d12
    class L0,L1 c1
    class L2,L3,L4,L5 c2
    class L6,L7 c3
    class L8,L9 c4
    style S1 fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style S2 fill:#f0fdf4,stroke:#16a34a,color:#14532d
    style S3 fill:#f5f3ff,stroke:#7c3aed,color:#4c1d95
    style S4 fill:#fff7ed,stroke:#ea580c,color:#7c2d12
```

## 設計上的幾個決定

- **任務由你送出,不是教學代跑。** 自己打過一次才記得住,而且花多少 token 該由你決定。
- **驗收看實際狀態,不問「做完了嗎」。** 它檢查分支、commit、PR 與檔案。少數幾課的完成條件是「你能用自己的話講出來」,那幾課會請你講一次。
- **prompt 用你的專案改寫。** 課程表裡是帶空格的範本,開課時才依專案現況填。
- **以 pstack 的檔案為準。** 每一課開始前會先讀 pstack 當下版本的 guide 與 skill。課程表與它們不一致時信它們,並告訴你課程表哪裡過時。
- **不可逆的事留給你。** 合併、部署、刪資料都不在教學的工作範圍內。你專案的 `CLAUDE.md` 高於這份教學。

## 檔案

```text
skills/
├── zh-TW/pstack-tutorial/   繁體中文版
│   ├── SKILL.md             教練的行為:怎麼開課、怎麼驗收、進度檔格式
│   └── lessons.md           十課的內容:要讀什麼、觀念、prompt 範本、完成條件
└── en/pstack-tutorial/      英文版,檔案與內容對應
    ├── SKILL.md
    └── lessons.md
```

想改課程內容就改 `lessons.md`。想改教法(例如每課的輸出格式)就改 `SKILL.md`。兩個語言版本要一起改。

## 參考資料

- [pstack 漫畫教室](https://notes-hub.peteraim.com/pstack/):用七話漫畫介紹 pstack 的入口、playbook、skill、principle、為什麼這樣設計,以及不同開發情境該用哪些 skill。想先有整體印象再開始上課,可以先讀這個。
- [pstack 原始碼與官方 guide](https://github.com/cursor/plugins/tree/main/pstack):每一課要讀的 guide 頁面與 skill 檔都在這裡,安裝後本機也有一份。

## 致謝

pstack 由 [poteto](https://x.com/poteto) 製作,以 MIT 授權釋出在 [cursor/plugins](https://github.com/cursor/plugins)。這份教學的觀念整理自 pstack 的 guide,不包含 pstack 的程式或文件本身。

## 作者

[Peter Chang](https://www.peteraim.com/)

## 授權

[MIT](LICENSE)。可以自由使用、修改、散布,保留授權聲明即可。
