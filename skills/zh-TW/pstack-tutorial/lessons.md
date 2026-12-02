# 課程表

每一課都拿使用者自己的專案當練習題。課程順序跟著「從一個想法做出第一個功能,再學會放手」走,所以與官方 guide 的頁碼順序不完全相同。

- 「讀」的路徑都相對於 pstack 的安裝資料夾 `<pstack>`。
- 「動手做」是範本。`<角括號>` 是開課時要依專案現況填的空格。
- 專案已經有程式時,第 2 到 4 課改拿「下一個還沒做的功能」當題目,不用從頭來過。

## 第 0 課 pstack 是什麼

- 讀:`docs/guide/README.md`、`README.md` 的 get started 與 usage 兩節。
- 前置條件:無。
- 觀念:pstack 的用法是「說目標,加上一個能判斷做完沒的檢查」,不用列步驟。`/pstack:poteto-mode` 是入口,它會挑一個 playbook(一份固定的步驟清單),步驟需要時再去叫其他 skill。principle 是它做決定時引用的規則,回覆裡會寫出用了哪一條。
- 動手做:這一課不跑任務。請使用者用自己的話寫一句這個專案的目標,再寫幾條「怎樣算做完」。兩者都留在對話裡,也建議寫進專案的 `CLAUDE.md`,後面每一課都會用到。
- 完成條件:使用者寫出目標,以及至少一條檢查方式。檢查方式必須是能通過或不通過的事,「做得好一點」不算。

## 第 1 課 設定模型與預算

- 讀:`docs/guide/01-setup.md`、`skills/setup-pstack/SKILL.md`、`docs/harness/claude-code.md` 的 setup-pstack 一節。
- 前置條件:無。
- 觀念:pstack 把工作分成幾種角色(寫程式、判斷與文字、審查 panel、swarm worker),每個角色可以指定模型與推理強度。預算越小越省 token。設定寫成一個 rule 檔,在新的 session 才生效。
- 動手做:

  ```text
  /pstack:setup-pstack
  ```

  提醒:個人的小專案從中等預算開始通常就夠。結尾它會問要不要產生 verification skill,專案還沒有跑得起來的 app 時先回答不要,第 5 課再做。
- 完成條件:模型設定的 rule 檔存在(位置以 `docs/harness/claude-code.md` 寫的為準),裡面有 `# budget` 那一行。

## 第 2 課 第一個任務:用原型做決定

- 讀:`docs/guide/02-poteto-mode.md`、`skills/poteto-help/references/prompting.md`、`skills/poteto-mode/playbooks/prototype.md`。
- 前置條件:第 1 課完成,而且是新的 session。
- 觀念:好的 prompt 寫目標、完成的檢查、要看到的證據、已知的限制,不寫「怎麼做」。遇到沒有前例的決定(新專案的技術架構、既有專案裡一個有好幾種做法的設計)時,pstack 的態度是用便宜的原型來比較,不要在紙上辯論(Exhaust the Design Space)。Prototype playbook 的產出是「決定」加上用完即丟的程式碼。
- 動手做:

  ```text
  /pstack:poteto-mode <一句話說明專案要做什麼,以及現況>。幫我決定<要決定的事>:做兩到三個最小原型來比較,每個都要能在本機跑起來,並做到<兩到三個能實測的最低要求>。給我比較表和你的建議,先不要開始做正式版。
  ```

- 觀察重點:回覆第一段有沒有先重述目標。待辦清單是不是 Prototype playbook 的步驟。它有沒有說明原型是拋棄式的。
- 完成條件:使用者選定一個方案,而且這個決定寫進了專案(例如 `CLAUDE.md`、`README.md` 或 `docs/` 裡有一段說明選了什麼、為什麼、沒選的是什麼)。

## 第 3 課 先定形狀再寫程式

- 讀:`docs/guide/04-design.md`、`skills/architect/SKILL.md`、`skills/interrogate/SKILL.md`。
- 前置條件:第 2 課完成,做法已選定。
- 觀念:`/pstack:architect` 在寫邏輯之前先把資料形狀、型別、模組邊界定下來(Foundational Thinking、Model the Domain)。`/pstack:interrogate` 讓不同模型來挑毛病,只留下跑得出證據的問題。不是每個任務都需要全部的設計步驟,guide 第 4 頁最後一節講怎麼拿捏。
- 動手做:

  ```text
  /pstack:architect 設計<核心資料或模組>。<用兩三句描述這個領域裡有哪些東西、彼此的關係、之後要怎麼查詢或統計>。先給我型別和模組形狀,以及呼叫端會怎麼用,不要寫實作。
  ```

- 觀察重點:它是不是先寫呼叫端的用法再定型別。有沒有把不合法的狀態擋在型別或 schema 之外,而不是留給程式檢查。
- 完成條件:專案裡有資料模型的型別定義或 schema 檔,並且已 commit。

## 第 4 課 做出第一個功能

- 讀:`docs/guide/05-build-and-clean.md`、`skills/poteto-mode/playbooks/feature.md`、`skills/tdd/SKILL.md`。
- 前置條件:第 3 課完成。
- 觀念:Feature playbook 的主對話負責設計與驗收,寫程式交給 `poteto-agent` 這個 subagent。commit 前會清理 diff,送審前會用 `/pstack:no-comments` 拿掉多餘註解。做完不等於「編譯過了」,要在真的介面上看到行為(Prove It Works)。
- 動手做:

  ```text
  /pstack:poteto-mode 做第一個功能:<使用者做得到的一件事,從輸入到看到結果>。在本機實際操作一次給我看,證明<存進去的值>和<畫面或輸出上的結果>是對得上的。
  ```

- 觀察重點:它有沒有開 subagent。最後的證據是真的操作結果,還是只說測試通過。它有沒有老實列出沒驗證到的部分。
- 完成條件:功能分支上有實作的 commit,而且回覆裡附了實際操作的證據(截圖、指令輸出或讀回的值)。

## 第 5 課 驗證與開 PR

- 讀:`docs/guide/06-verify-and-ship.md`、`skills/create-verification-skill/SKILL.md`、`skills/poteto-mode/playbooks/opening-a-pr.md`。
- 前置條件:第 4 課完成,有一個跑得起來的 app。
- 觀念:verification skill 是寫給 agent 用的「怎麼像使用者一樣操作這個 app」說明書,放在專案裡。有了它,agent 能自己檢查成果,不用每次交回來給人看。guide 說這是整套裡回報最高的一步。PR 的標題與內文有固定格式,其中驗證的段落要分清楚「驗證了什麼」與「沒有驗證的」。合併的方式照專案自己的規則。
- 動手做(分兩次送):

  ```text
  /pstack:create-verification-skill
  ```

  ```text
  /pstack:poteto-mode 把目前分支的工作開成 PR。
  ```

- 觀察重點:verification skill 交付前有沒有自己先跑過一次證明可用。驗證用的資料是不是與平常開發用的分開。PR 內文有沒有寫明這次的範圍與沒做的事。
- 完成條件:專案裡有 verification skill(通常是 `.claude/skills/verify-*/SKILL.md`),而且看得到開好的 PR。

## 第 6 課 讀懂已經寫好的程式

- 讀:`docs/guide/03-understand.md`、`skills/how/SKILL.md`、`skills/why/SKILL.md`、`skills/teach/SKILL.md`。
- 前置條件:專案裡有第 4 課做出來的程式。
- 觀念:`/pstack:how` 講程式現在怎麼運作,`/pstack:why` 從 commit 與 PR 的紀錄找出為什麼長這樣,`/pstack:teach` 把兩者合起來講到懂。這三個都是唯讀的。subagent 寫的程式不是你寫的,出貨前用這幾個 skill 把它變成你懂的程式。
- 動手做:

  ```text
  /pstack:teach 從我<做某個操作>到<結果出現在畫面上>,中間經過哪些程式?分段教,一次只講一段,每段講完先停下來問我一個問題,我答對才講下一段。答錯就換個說法再講一次。
  ```

  「分段、每段考一題」是刻意加的。一口氣講完整條路徑,聽的當下覺得懂,事後多半講不出來。
- 觀察重點:它有沒有標出哪些是程式碼裡看到的、哪些是推論。它指的行號自己打開檔案對一次,看是不是真的寫在那裡。
- 完成條件:使用者能用自己的話說出資料從輸入到畫面的路徑。請使用者不看筆記講一次,至少要講到三件事:寫入與顯示是不是同一個請求或同一段流程、儲存的地方多了什麼、畫面上的數字或結果是存起來的還是現算的。

## 第 7 課 用一句話導正方向

- 讀:`docs/guide/08-principles.md`、`skills/poteto-help/references/prompting.md` 的 Steer in one line。
- 前置條件:至少跑過一次 `/pstack:poteto-mode`。
- 觀念:agent 走偏時不用寫長篇糾正。重述目標,或直接點名一條 principle 就夠,因為它已經讀過那條規則。先記三條最常用的:Prove It Works(拿出真的證據)、Laziness Protocol(用最小的改動)、Fix Root Causes(修原因不修症狀)。檢查它有沒有真的照做:回覆裡要寫出那條 principle 改變了哪個決定。「new task」可以讓 mode 重新挑 playbook。
- 動手做:找一個小修改,故意只說一半,等它回報後再用一句話導正。

  ```text
  /pstack:poteto-mode <一個只影響顯示或格式的小修改,寫清楚哪裡要改、哪裡維持原樣>。
  ```

  等它回報後接著送:

  ```text
  套用 prove it works。用 verification skill 實際操作,給我看真的畫面上的結果,並對上儲存的值。不要只給測試結果。
  ```

- 觀察重點:第一次回報時它拿什麼當「做完」的證據。導正之後,回覆有沒有寫出哪一條 principle 改變了哪個決定。它有沒有守住範圍,只動該動的那一層。
- 完成條件:使用者實際送過一次點名 principle 的導正,並看到回覆因此改變。

## 第 8 課 讓它自己跑一段時間

- 讀:`docs/guide/07-overnight.md`、`skills/show-me-your-work/SKILL.md`、`skills/poteto-mode/playbooks/autonomous-run.md`。
- 前置條件:第 5 課完成。guide 的說法是先建立信任再放手,沒有 verification skill 就不要跑無人看管的任務。
- 觀念:無人看管的任務需要一份合約,有五個要素:每一輪都能跑的完成檢查(不是時間長度)、獨立的 worktree、事先回答它會停下來問的事、一份決策紀錄、以及卡住時的出口。`/pstack:show-me-your-work` 會把決定記成 TSV,一列一個決定,回來照著稽核,先看 Attention 那一段。完成檢查要比對原始的值,不要比對四捨五入或格式化之後的顯示文字,否則可能永遠過不了,或是逼它去改不該改的地方。
- 動手做:這一課可以只讀不跑。想試的話挑一個範圍明確的任務:

  ```text
  /pstack:poteto-mode 我要離開一個小時。<一個範圍明確的功能>。完成的檢查是用 verification skill 實際操作後,<一個可以比對的等式或條件,比原始值>。從主分支開新的 worktree 做,commit 不用問我,留一份決策紀錄並 commit 進分支。卡住超過二十分鐘就停下來寫原因。不要合併、不要部署。
  ```

  回來後在同一個對話送:

  ```text
  /pstack:show-me-your-work 告訴我你剛才做了什麼
  ```

- 觀察重點:決策紀錄每一列的證據是不是指得到的東西(commit、檔案路徑、截圖)。它有沒有守住「不合併、不部署」。完成條件有沒有被悄悄改寬。
- 完成條件:讀完並能說出合約的五個要素;或實際跑過一次並看過決策紀錄。兩者擇一。

## 第 9 課 把它變成你的

- 讀:`docs/guide/09-make-it-yours.md`、`skills/reflect/SKILL.md`、`skills/correct/SKILL.md`、`skills/automate-me/SKILL.md`。
- 前置條件:累積了幾次真實的使用紀錄。
- 觀念:三個工具幫你把 pstack 改成自己的。`/pstack:reflect` 把剛結束的任務學到的事變成 skill 修改,只留會改變未來做法的教訓,等你同意才動檔案。`/pstack:correct` 找出你反覆糾正 agent 的錯誤,盡量用結構擋掉:架構最強,其次是型別或 lint,再來是測試,文件排最後。`/pstack:automate-me` 從你的對話紀錄草擬一個你自己的 mode。同一個失敗出現第二次,再加 skill 或檢查。
- 動手做:`/pstack:reflect` 只讀當下那個對話,所以要回到剛跑完任務的那個對話送,例如第 8 課的那一個:

  ```text
  /pstack:reflect 回顧這次執行。有哪些該寫進專案的 skill 或規則,讓下次不用再踩一次?我注意到<一到三件你覺得卡住或重工的事>。先列提議給我看,我同意的才改。
  ```

- 觀察重點:它是不是先列提議、等你同意才改。修改有沒有落在你專案自己的 skill 或規則檔,而不是散在 pstack 的原始檔裡。它有沒有把只發生一次的事放進待觀察,而不是全部寫成規則。
- 完成條件:至少一個你同意的修改已 commit;或你看過提議後決定都不採用。兩者都算完成。
