# 邏輯公式定理證明系統（Kotlin）—AGENTS Introduction

本專案目標是用 Kotlin 建立一個「可推導命題邏輯 / 一階邏輯（含等號）/ Horn clause」的推理核心，並且**一定要輸出可檢查的 proof object（證明步驟）**，以利後續做 proof replay、視覺化、以及獨立 proof checker。

---

## 1) 範圍與里程碑

### 範圍（Phase 0 → Phase 2）
- Phase 0（最小可行）
  - Horn clause（Prolog 風格）推理：facts/rules/query。
  - Unification（含 occurs-check 的策略可配置）。
  - SLD/SLDNF（可先不做 NAF 或先限制使用方式）推導過程**完整紀錄成 proof tree**。
- Phase 1（擴展）
  - 命題邏輯：CNF + resolution 或 natural deduction（擇一為主），輸出 proof object。
  - 一階邏輯（不含等號或先把等號當一般 predicate）：resolution + unification + proof。
- Phase 2（等號推理）
  - 把 `=` 升級成真正「等式推理」：rewrite/paramodulation/congruence closure（需選策略，見第 5 節）。

### 非目標（先不做）
- 完整互動式 proof assistant（如 Lean/Coq 式 tactic scripting）。
- SMT（除非後續要拿來做反例/子問題求解）。

---

## 2) 技術路線：Kotlin 端可用的 Logic Programming Library

這裡把「求解器」與「proof object 生成」拆開：library 用來提供 term/clauses/unification/求解能力參考或復用；proof object 則由我們的推理引擎層自行**顯式紀錄**，確保可重播、可驗證。

### 路線 A：miniKanren / relational（像 Clojure core.logic）
- **klogic（miniKanren in Kotlin）**：強型別的 relational programming（miniKanren）嵌入 Kotlin，並指出很適合用於 theorem-proving、puzzle solving 等以邏輯查詢表達的問題。[page:1]  
- klogic 的關鍵特性包含：disequality constraints、typed logic terms（編譯期阻止不相容型別 unify）、wildcard logic variables。[page:1]  
- 風險/代價：klogic 主要面向「關係式查詢」與「回傳 substitutions/constraints」，要輸出傳統推導步驟（proof tree）通常仍需在搜尋/關係構造層額外累積 trace（不然很容易只得到答案，得不到可檢查的推導過程）。

### 路線 B：Prolog / Horn clause（最貼近「推導步驟」）
- **2P-Kt + Kotlin Prolog DSL（tuProlog 生態）**：論文提出用 Kotlin DSL 將 Prolog 的 LP 能力直接帶進 Kotlin，讓 OOP/FP 程式可在同一語言內使用 LP。[page:0]  
- 該論文明確整理了 Prolog 的 Horn clause 觀點（`H :- B1, ..., Bn`）、執行方式靠 SLD resolution，並以 unification 產生 MGU 與 substitution 作為核心機制。[page:0]  
- 2P-Kt 生態在論文中也描述成「可用 Kotlin 表達 terms/clauses/theories、做 unification、並用 Prolog 的 SLDNF 解題」的框架型 API。[page:0]  
- 優勢：若我們把 proof object 定義成 SLD derivation tree，Prolog/Horn clause 的每一步（選 sub-goal、套用規則、unify 得 substitution、展開子目標）都很自然能映射成可檢查節點。[page:0]  

> 建議：**Phase 0 先以 Horn clause / SLD 推導為主線**，因為最容易把「推導步驟」具體化成 proof object；命題/一般一階邏輯則在 Phase 1 用 resolution 或 natural deduction 補上。

---

## 3) Proof Object 設計（必做核心）

proof object 的原則：**可序列化、可 replay、可獨立檢查**（proof checker 不依賴搜尋策略）。

### 3.1 Horn clause（SLD）proof tree（最小可行）
建議定義：

- `Term`：Var / Const / Struct(f, args)
- `Atom`：Predicate(name, args)（也可用 Struct 表示）
- `Clause`：Head :- Body*（Fact 視為 Body 空）
- `Subst`：Map<Var, Term>（需要 compose 與 apply）
- `Proof`（重點）：
  - `Resolve(goalAtom, clauseId, mguSubst, children: List<Proof>)`
  - `Axiom(goalAtom, factId, mguSubst)`（可視為 Resolve 的特例）
  - `Fail(goalAtom, reason)`（可選：debug / explain 用）

**驗證方式（proof checker）**：從根節點開始，逐步檢查每個 `Resolve`：
1) `goalAtom` 與 `clause.head` 的 unification 是否產生 `mguSubst`（或我們允許的 unifier）。  
2) 對 clause body 的每個子目標，children 是否依序證出（套用 substitution 後）對應的 atom。  
3) 全樹合成後，根 query 是否被證出（以及最終 answer substitution 是否一致）。  

### 3.2 命題/一階邏輯 proof object（Phase 1）
兩種常見路線（二選一先做）：
- **Resolution proof**：CNF 子句集 → resolve 直到空子句；proof object 是一個 DAG（每個 derived clause 記錄父子句 + pivot literal + substitution）。  
- **Natural deduction / Sequent calculus**：proof object 較人類可讀，但規則多、工程量大；適合之後做展示層或教學模式。

---

## 4) 模組化架構與 AI 團隊分工（Agents）

### 4.1 模組切分（建議）
- `logic-ast`
  - Terms / Atoms / Formulas（Prop + FOL）
  - Pretty printer + alpha-renaming（避免變數捕獲）
- `unification`
  - Unify(term, term) → Subst?（occurs-check 策略可配置）
  - Subst compose/apply
- `horn-engine`
  - Parser/DSL（可先 hardcode API，再加 parser）
  - SLD 搜尋（DFS/BFS 可配置）、避免無限迴圈（深度限制、tabling 先不做）
  - **Proof recording**（每一步都回傳 `Proof + AnswerSubst`）
- `proof`
  - Proof data model（序列化：JSON/CBOR）
  - Proof checker（獨立、可重播）
  - Proof pretty-printer（輸出推導樹或步驟列表）
- `fol-resolution`（Phase 1）
  - CNF 轉換、Skolemization（需要明確規格）
  - Resolution + proof DAG

### 4.2 建議的 Agent 角色（可直接用來開新對話串）
- Agent: **Logic Spec Lead**
  - 任務：定義語言片段（Horn/Prop/FOL）、語法、等號語義、proof object 規格、以及每個 inference rule 的檢查條件。
- Agent: **Kotlin Core Engineer**
  - 任務：實作 AST、unification、substitution、alpha-renaming、以及基礎資料結構效能（持久化結構或共享結構）。
- Agent: **Horn Prover Engineer**
  - 任務：SLD 引擎 + proof recording + proof checker；先讓 Horn clause 能跑通端到端。
- Agent: **Proof UX / Serialization**
  - 任務：proof 的 JSON schema、pretty-print、最小 viewer（CLI 或簡單 UI），以及 regression fixtures（固定輸入輸出）。
- Agent: **FOL/Resolution Engineer（Phase 1）**
  - 任務：CNF、Skolem、resolution、proof DAG；與 proof checker 協議格式一致性。

---

## 5) 重大決策點（先定清楚，避免後期返工）

### 5.1 量詞與變數管理
- Horn clause：通常可把規則視為全稱量化（head/body 的變數），query 視為存在量化；需要一個一致的變數 freshening/rename 策略（每次套用 clause 時做 fresh copy）。
- 一階邏輯（Phase 1）：Skolemization 與變數標準化要寫進規格與 proof object（不然 proof replay 會不穩）。

### 5.2 等號（=）要採用哪種推理
- 選項 A：先把 `=` 當一般 predicate（最簡單，但不是真正等式推理）。
- 選項 B：加入 rewrite（定向等式）步驟：proof node 需要 `Rewrite(term, rule, position)`。
- 選項 C：完整等式推理（例如 paramodulation / superposition）：工程量最大，但最一般。

### 5.3 搜尋策略與可重現性
- Proof object 應獨立於搜尋策略（DFS/BFS/啟發式），同一個 proof tree 只要 checker 通過就算有效。
- 若要「解釋為何失敗」，可額外記錄 `Fail` 節點與剪枝原因，但不要影響核心正確性。

---

## 附：Phase 0 的最小端到端 Demo（建議驗收條件）
- 輸入：一組 Horn rules + facts + query。
- 輸出：
  1) 全部 solutions（substitutions）。
  2) 每個 solution 一棵 proof tree（或共享成 DAG）。
  3) proof checker 對每棵 proof 驗證通過（CI 必跑）。

