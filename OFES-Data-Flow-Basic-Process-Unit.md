# 概念モデリング（OFES）：データフローアクションモデル・基本プロセス部品仕様書（存在の形式 *Ordo Forma Est* 準拠版）

- Version : 1.0.0
- Date : 2026/12/07

本仕様書は、単一の意味の場（\(\mathcal{C}_{\mathrm{SUB}}\)）における動的振る舞い（Paper 2）および意味の場間の構造変換・ブリッジ（Paper 3）を記述する対称モノイド圏 \(\mathcal{DF}\) と、その厳密なテキスト構文（**New OAL**）の完全リファレンスである。

---

## 1. データフローアクションモデルの4大定義とスコープ

データフローアクションモデル（基本プロセス部品とデータフローワイヤーの組み合わせ）は、本モデリング体系において手続き的な命令列（Doing）ではなく、線形論理の資源フローに基づく副作用のない「等式論理（Being）」として定式化される。

空間のスコープとカプセル化の規則に基づき、アクションモデルが記述される領域は以下の **4種類のみ** に厳密に限定される。

1. **Entry Action（エントリアクション）**：
   状態モデルの遷移先状態に紐づき、事象付随データ（Supplemental Data）・現在状態 \(\mathcal{F}_n\)・外部実体 \(\mathcal{EE}\) を入力として、インスタンスの生成・消滅、特徴値更新、リンクの張り替え、事象発行を行い、意味の場全体の状態を \(\mathcal{F}_n \to \mathcal{F}_{n+1}\) へとアトミックに変形させる（戻り値なし）。
2. **Mathematical Property（数理特徴値）**：
   概念クラスの特徴値に紐づき、参照された瞬間にその時点の意味の場の全状態 \(\mathcal{F}_n\) と \(\mathcal{EE}\) のみを入力（引数は取らない）として副作用ゼロで自動計算し、自分自身（`SELF`）の当該特徴値への等式固定（`SELF.prop = expr;`）によって一意に閉じる導出射（\(\mathcal{F}_n(A) \to \mathcal{F}_n(T)\)）。
3. **Class Function（概念クラス関数）**：
   概念クラスのソートに紐づくドメイン内部の共通純粋計算パーツ（外部からの直接呼び出しは禁止）。**現在の意味の場のインスタンス状態（\(\mathcal{F}_n\) の個体集合やリンク構造）の入力・参照および更新・事象発行は一切禁止**され、明示的に渡される静的データ型引数・CIM の不変のスキーマ構造（形式）・\(\mathcal{EE}\) からの出力のみを入力とし、戻り値（`return`）で閉じる純粋射。
4. **Domain Function（ドメインファンクション）**：
   特定の概念クラスには帰属せず、意味の場全体の外部境界に紐づく境界合成射（\(F_{\mathrm{dom}} : \bigotimes_{i=1}^p T_{\mathrm{in}, i} \to \bigotimes_{j=1}^q T_{\mathrm{out}, j}\)、入出力は静的データ型 \(\mathcal{D}_{\mathrm{static}}\) のみ）。別の意味の場（ブリッジ・構造変換）や外部シミュレータに対して開かれた公開窓口（自ドメイン内部からの再帰的呼び出しは禁止）であり、状態 \(\mathcal{F}_n\) の読み取り・更新および事象発行が可能である（出力は内部構造を忘却して射影した「状態の内包（Intension）」そのものである）。

| アクションモデルのスコープ | 入力データフロー源 | インスタンス状態 \(\mathcal{F}_n\) の読み取り | インスタンス状態 \(\mathcal{F}_n\) の更新・事象発行 | 出力の閉じ方 |
| :--- | :--- | :--- | :--- | :--- |
| **1. エントリアクション**<br>（Entry Action） | 事象付随データ（Supplemental Data）＋ 状態 \(\mathcal{F}_n\) ＋ \(\mathcal{EE}\) | **可**<br>（Read / Select） | **可**<br>（場全体を \(\mathcal{F}_n \to \mathcal{F}_{n+1}\) へ更新） | 意味の場全体の確定状態 \(\mathcal{F}_{n+1}\)<br>（戻り値なし） |
| **2. 数理特徴値**<br>（Mathematical Property） | その時点の意味の場の全状態 \(\mathcal{F}_n\) ＋ \(\mathcal{EE}\)（引数なし） | **可**<br>（Read / Select） | **禁止**<br>（副作用ゼロ） | 自分自身（`SELF`）の当該特徴値への等式固定 |
| **3. 概念クラス関数**<br>（Class Function） | 関数入力引数（静的データ型）＋ **CIM のスキーマ構造（形式）** ＋ \(\mathcal{EE}\) | **禁止**<br>（状態データ不可） | **禁止**<br>（純粋計算のみ） | 関数の戻り値データフロー（`return`） |
| **4. ドメインファンクション**<br>（Domain Function） | 境界入力パラメータ（静的データ型）＋ 状態 \(\mathcal{F}_n\) ＋ \(\mathcal{EE}\) | **可**<br>（Read / Select） | **可**<br>（場全体の更新・事象発行） | 境界出力データフロー<br>（状態の内包の射影） |

---

## 2. 基本プロセス部品の本質：スキーマに基づく「ひな型性」

データフロー内に配置されるすべての基本プロセス部品（バブル）は、単一の汎用的なプログラムコードではない。これらは、「概念情報モデル（商 2-圏 \(\mathcal{C} \equiv CG/\mathcal{R}\)）や状態モデルというスキーマ（型システム）が決定した瞬間に、その意味の場の中に一意に自動的に立ち上がる固有の関数記号（射）」である。

すべての部品は、入力ワイヤー上に線形論理テンソル積（\(\otimes\)）として必要なデータ（資源）が 100% 揃った瞬間にのみ評価（駆動）される。

---

## 3. 網羅的・基本プロセス部品カタログ（①〜⑯）

### ① 実体の顕現（Create Object Instance）
- **インプット（入力資源）**:
  概念クラス \(A \in \mathcal{K}\) の識別種別記号（キーレター）、および特徴値（属性）ごとのデータ（指定は任意。空集合も許容）。
- **アウトプット（出力資源）**:
  新しくこの世界に顕現した、ただ 1 つのインスタンス参照型 \(\mathrm{Ref}(A)\)。
- **New OAL シンタックス**:
  ```text
  CREATE INSTANCE uniqueRef OF ClassKL [PropA: valueA, PropB: valueB];
  ```
  （※特徴値の指定は大括弧内の任意。省略された場合はトポス内部論理の初期値または基底状態が自動固定される）
- **圏論的数学形式（状態の変化）**:
  現在の状態（インスタンス関手 \(\mathcal{F}\)）の台集合に対して、新しい元 \(a_{\mathrm{new}}\) を追加する、始対象 0 からの押し出し（Pushout）プロセスである。ある一瞬のアクション実行途上において、インスタンス関手 \(\mathcal{F} : \mathcal{C} \to \mathbf{2\text{-}Set}\) を、新たな過渡的状態関手 \(\mathcal{F}'\) へと局所的に変容させる。
  \[\mathcal{F}'(A) = \mathcal{F}(A) \sqcup \{a_{\mathrm{new}}\}\]
  インプットで指定された特徴値データ群（\(v_i \in \mathcal{F}(T_i)\)）は、この顕現の瞬間に特徴射 \(\mathrm{attr}_i : A \to T_i\) の像として、以下の等式拘束によって同時固定される。
  \[\mathcal{F}'(\mathrm{attr}_i)(a_{\mathrm{new}}) = v_i\]
  さらに、このプロセスが完了した瞬間、公理 C-1 および公理 C-1.5 に基づき、識別子射 \(\alpha_I\)（永続的一意空間 \(\mathcal{D}_{\mathrm{UID}}\) を含む）が全時空（現在・過去・未来）を通じて厳密なモノ射（単射）であることが空間的に強制され、一意な識別子が自動的に確定する。
  \[\mathcal{F}'(\alpha_I) : \mathcal{F}'(A) \hookrightarrow \prod_{i \in I} \mathcal{F}'(T_i) \quad (\mathrm{Monomorphism})\]

---

### ② 実体の消滅（Delete Object Instance）
- **インプット（入力資源）**:
  消滅させるただ 1 つのインスタンス参照型 \(\mathrm{Ref}(A)\)。
- **アウトプット（出力資源）**:
  なし（終対象 1 への脱落、またはワイヤーの消滅）。
- **New OAL シンタックス**:
  ```text
  DELETE INSTANCE uniqueRef;
  ```
- **圏論的数学形式（状態の変化）**:
  存在していた特定の元 \(a \in \mathcal{F}(A)\) を、集合の台から除外する局所的な余押し出しプロセスである。インスタンス関手 \(\mathcal{F}\) から該当する元を完全に排除した次なる過渡的状態関手 \(\mathcal{F}'\) への変形として定式化される。
  \[\mathcal{F}'(A) = \mathcal{F}(A) \setminus \{a\}\]
  このとき、多重度 `1` の意味的リンクで繋がった相手方のインスタンスが存在している場合であっても、本部品は相手方の状態とは関係なく単独で削除を瞬時に実行する。除外された元 a に紐づいていたすべての既存の意味的リンク射 r の像は、集合圏（トポス）の補集合写像によって自動的に空空間へと押し流される。
  \[\mathcal{F}'(r)(a) = \emptyset\]
  この削除によって一時的に発生するリレーションシップの過渡的不整合（宙ぶらりんな状態）は、エントリアクションの実行がすべて完了する「状態確定時（Run-to-Completion）」までに他部品（`unrelate` 等）によって解消され、\(\mathcal{F}_{n+1} \in \mathrm{Valid}(\mathcal{C})\) が満たされていればよい（二段階整合性検証）。部品レベルでの事前チェックによる実行拒絶は一切行わない。

---

### ③ 特徴値の参照（Read Property）
- **インプット（入力資源）**:
  特定のインスタンス参照型 \(\mathrm{Ref}(A)\)（\(A \in \mathcal{K}\)）、および評価したい特徴射 \(\mathrm{attr} : A \to T\)（\(T \in \mathcal{D}_{\mathrm{static}}\)）。
- **アウトプット（出力資源）**:
  評価された特徴値データであり、静的データ型空間 T の台集合に属するただ 1 つの元（値）。
- **New OAL シンタックス**:
  ```text
  valueContainer = uniqueRef.PropA;
  ```
- **圏論的数学形式（状態の評価と型の一致）**:
  その時点の過渡的状態関手 \(\mathcal{F}'\) において、対象オブジェクト A の特徴値射 \(\mathrm{attr}\) が \(\mathbf{2\text{-}Set}\) 内で具体化された関数 \(\mathcal{F}'(\mathrm{attr})\) を、特定の引数 \(a \in \mathcal{F}'(A)\) に対して評価する、状態を変形させない静的な空間射影である。
  \[\mathrm{read} : \mathcal{F}'(A) \longrightarrow \mathcal{F}'(T) \quad \left( a \mapsto \mathcal{F}'(\mathrm{attr})(a) \right)\]
  出力されるデータ資源の型は、特徴射 \(\mathrm{attr}\) のターゲット型 \(T \in \mathcal{D}_{\mathrm{static}}\) と完全に一致することが関手の定義により保証され、型不整合の発生は構造的に排除される。

---

### ④ 特徴値の更新（Update Property / Assign）
- **インプット（入力資源）**:
  値を書き換える対象のインスタンス参照型 \(\mathrm{Ref}(A)\)、書き換え対象の特徴射 \(\mathrm{attr} : A \to T\)、および代入する新しいデータ資源（型 \(T \in \mathcal{D}_{\mathrm{static}}\) の元 \(v_{\mathrm{new}}\)）。
- **アウトプット（出力資源）**:
  なし（終対象 1 への脱落、またはワイヤーの消滅）。
- **New OAL シンタックス**:
  ```text
  ASSIGN uniqueRef.PropA = valueExpression;
  ```
  （※左辺に指定できるのは純粋な静的特徴値のみとし、$\mathcal{D}_{\mathrm{REF}}$（参照特徴値）をこの代入構文で直接操作することは New OAL の言語文法レベルで完全に遮断・排除される）
- **圏論的数学形式（状態の変化と型の境界ガード）**:
  書き換えモナド $\mathcal{T}_P$ により、現在の過渡的状態関手 $\mathcal{F}'$ から特定の元 $a \in \mathcal{F}'(A)$ に対する特徴関数の割り当てのみを書き換えた次なる過渡的状態関手 $\mathcal{F}''$ への代数的変形プロセスである。
  $$\mathcal{F}''(\mathrm{attr})(a) = v_{\mathrm{new}}$$
  このとき、入力データ資源の元 $v_{\mathrm{new}}$ は、$T$ が内包する部分対象の包含射 $m : T_{\mathrm{sub}} \hookrightarrow T$ の内部に存在すること（値域制限や列挙束の範囲などの空間的制約をすべて満たしていること）が実行の絶対条件（即時型ガード）となる。境界を超えている場合、この射は組成不可能となり、即座に始対象 $0$（空空間）へと自己崩壊する。
### ⑤ 意味的リンクの結合（Relate）
- **インプット（入力資源）**:
  接続する 2 つのインスタンス参照型 \(\mathrm{Ref}(A)\) および \(\mathrm{Ref}(B)\)（\(A, B \in \mathcal{K}\)）、対象とするリレーションシップ射のペア \((r^{\rightarrow}, r^{\leftarrow})\)。関連クラス（Associative Class）を媒介する場合は、関連クラスのインスタンス参照型 \(\mathrm{Ref}(R)\) が加わる。
- **アウトプット（出力資源）**:
  なし（終対象 1 への脱落、またはワイヤーの消滅）。
- **New OAL シンタックス**:
  ```text
  // 1. Binary（二項リレーション）の結合
  relate a to b across R1.'phrase';

  // 2. Associative（関連クラス付きリレーション）の結合
  relate a to b across R2.'phrase' using assocInst;

  // 3. Is-a（特化関係）の結合
  relate subInst to superInst across R3;
  ```
- **圏論的数学形式（状態の変化とトポロジー拘束）**:
  現在の過渡的状態関手 \(\mathcal{F}'\) から、指定されたトポロジーに則って意味的リンクを成立させた次なる過渡的状態関手 \(\mathcal{F}''\) への代数的変形プロセスである。接続の種別に応じて、以下の幾何学的拘束が \(\mathbf{2\text{-}Set}\)（トポス内部論理）で強制される。
  1. **Binary**: 元 \(a \in \mathcal{F}'(A)\) と \(b \in \mathcal{F}'(B)\) に対し、対向する射の像を直接接続する。
     \[\mathcal{F}''(r^{\rightarrow})(a) = b \quad \Longleftrightarrow \quad \mathcal{F}''(r^{\leftarrow})(b) = a\]
  2. **`Is-a`**: サブクラスインスタンス \(c \in \mathcal{F}'(C_i)\) がスーパークラス \(s \in \mathcal{F}'(S)\) に包含射 \(\iota_i : C_i \to S\) を介して結合される（公理 C-3 の余積構造：\(\mathcal{F}''(\iota_i)(c) = s\)）。
  3. **Associative**: 関連クラスインスタンス \(r_{\mathrm{inst}} \in \mathcal{F}'(R)\) をスパン頂点として結合する。公理 C-2 に基づき、媒介射 \(\langle p_A, p_B \rangle : R \to A \times B\) の像として \(\mathcal{F}''(\langle p_A, p_B \rangle)(r_{\mathrm{inst}}) = \langle a, b \rangle\) が強制され、この媒介射が厳密なモノ射（単射）であることが即時型ガードとして空間的に強制される。
     \[\mathcal{F}''(\langle p_A, p_B \rangle) : \mathcal{F}''(R) \hookrightarrow \mathcal{F}''(A) \times \mathcal{F}''(B) \quad (\mathrm{Monomorphism})\]
  ソート不整合、対角線埋没（(a, a) の自己ループ）、および媒介モノ射二重結合違反は発生した瞬間に始対象 0 へ崩壊する。多重度制約（`0..1` 等）の違反は、状態確定時（Run-to-Completion）までに解消されていなければ特異点として検知され、\(\mathrm{Valid}(\mathcal{C})\) への射を失い始対象 0 へ崩壊する。

---

### ⑥ 意味的リンクの分離（Unrelate）
- **インプット（入力資源）**:
  切断する 2 つのインスタンス参照型 \(\mathrm{Ref}(A)\) および \(\mathrm{Ref}(B)\)、対象とするリレーションシップ射のペア。関連クラスを媒介している場合は、その関連クラスのインスタンス参照型 \(\mathrm{Ref}(R)\) が加わる。
- **アウトプット（出力資源）**:
  なし（終対象 1 への脱落、またはワイヤーの消滅）。
- **New OAL シンタックス**:
  ```text
  // 1. Binary（二項リレーション）の分離
  unrelate a from b across R1.'phrase';

  // 2. Associative（関連クラス付きリレーション）の分離
  unrelate a from b across R2.'phrase' using assocInst;

  // 3. Is-a（特化関係）の分離
  unrelate subInst from superInst across R3;
  ```
- **圏論的数学形式（状態の変化）**:
  現在の過渡的状態関手 \(\mathcal{F}'\) から、既存の意味的リンクの結合を解除した次なる過渡的状態関手 \(\mathcal{F}''\) への代数的変形プロセスである。
  1. **Binary**: 元 \(a \in \mathcal{F}'(A)\) と \(b \in \mathcal{F}'(B)\) の間に存在していた射の像を排出し、補集合の空空間へと書き換える。
     \[b \notin \mathcal{F}''(r^{\rightarrow})(a) \quad \Longleftrightarrow \quad a \notin \mathcal{F}''(r^{\leftarrow})(b)\]
  2. **`Is-a`**: スーパークラスとの包含関係の紐付けを解除し、余積対象の非交和分割から元を切り離す。
  3. **Associative**: 関連クラス R を媒介とするスパン結合を解除し、媒介モノ射の像から該当ペア \(\langle a, b \rangle\) を除外する。関連クラスインスタンス \(r_{\mathrm{inst}}\) 自体を台集合から削除（`delete`）するか否かは完全に直交しており、状態確定時までにモデラーの意図に従って解決すればよい。

---

### ⑦ 全域空間探索（Select From Instances Of）
- **インプット（入力資源）**:
  対象とする概念クラス \(A \in \mathcal{K}\) の識別種別記号（キーレター）、および任意の `WHERE` 条件式（述語）。
- **アウトプット（出力資源）**:
  - `ANY` の場合: インスタンス参照型 \(\mathrm{Ref}(A)\)（テキスト上は便宜的に `NULL` を許容する参照型として扱われる）。
  - `MANY` の場合: 順序性を持たないインスタンスセット型 \(\mathrm{Set}(A)\)（空集合を含む）。
- **New OAL シンタックス**:
  ```text
  // 1. 条件に合う任意の1つを探索
  select any dest from ClassKL where condition;

  // 2. 条件に合うすべての集合を探索
  select many destSet from ClassKL where condition;
  ```
- **圏論的数学形式（全域空間からの引き戻しと空の挙動）**:
  関係の繋がりに依存せず、その時点の過渡的状態関手 \(\mathcal{F}'\) における概念クラス A の全体空間 \(\mathcal{F}'(A)\) から、`WHERE` 句が指定する条件を満たす部分対象を切り出す幾何学的引き戻し（Pullback）プロセスである。`WHERE condition` は部分対象分類子 Ω への特性写像 \(\chi : \mathcal{F}'(A) \to \Omega\) として定式化され、真理値 \(\mathrm{True}\) をとる部分対象 \(A_{\mathrm{sub}}\) が一意に切り出される。
  \[A_{\mathrm{sub}} = \{a \in \mathcal{F}'(A) \mid \chi(a) = \mathrm{True}\}\]
  1. **`MANY`（集合出力）の場合**:
     切り出された部分対象 \(A_{\mathrm{sub}}\) の全元が、順序を持たない集合 \(\mathrm{Set}(A)\) として出力される。該当なしの場合は空集合（∅）が正当な集合の像として出力される。
  2. **`ANY`（単一出力）の場合**:
     切り出された部分対象 \(A_{\mathrm{sub}}\) から選択公理に基づき任意の 1 元を選び出して \(\mathrm{Ref}(A)\) として出力する。該当が存在せず \(A_{\mathrm{sub}} = \emptyset\) となった場合、テキスト表現上は便宜的に `NULL` を保持するが、データフロー幾何学上は**「出力ワイヤーそのものが消滅し、終対象 1 へ脱落（資源の喪失）」**として処理され、後続の依存実行線を遮断する。

---

### ⑧ トポロジー空間探索（Select Related By）
- **インプット（入力資源）**:
  起点となる単一のインスタンス参照型 \(\mathrm{Ref}(S)\)、および各段階ごとに独立した局所 `WHERE` 空間制約と不動点修飾キーワード（`flux` / `root` / `leaf`）を付与可能な、フレーズ付きリレーションシップの合成パス。
- **アウトプット（出力資源）**:
  - `ONE` の場合: 幾何学的にただ 1 つの実在を要請するインスタンス参照型 \(\mathrm{Ref}(A)\)（対象不在の場合は空間の憲法破綻として即座に始対象 0 へ崩壊する）。
  - `ANY` の場合: インスタンス参照型 \(\mathrm{Ref}(A)\)（該当なしで出力ワイヤー消滅・終対象 1 へ脱落）。
  - `MANY` の場合: 順序性を持たないインスタンスセット型 \(\mathrm{Set}(A)\)（空集合を含む）。
- **New OAL シンタックス**:
  ```text
  // 1. 多段ホップと局所WHERE、およびTARGETキーワードの適用例
  select many destSet related by employee->Company[R1.'is employed by' WHERE TARGET.current == True]->Office[R2.'locates at' WHERE TARGET.region == "Tokyo"];

  // 2. 一列に並ぶ関係（多重度0..1）の末端（flux）および先頭（root）を一撃で射止める例
  select one lastNode related by firstNode->Node[R3.'next' flux WHERE TARGET.status == "Active"];
  select one firstNode related by lastNode->Node[R3.'prev' root];

  // 3. ツリー構造の下位の全末端（葉ノード：leaf）を一挙に全並列で吸い上げる例
  select many leafSet related by rootNode->Component[R4.'child' leaf WHERE TARGET.depth > 2];
  ```
- **リレーションシップ・ナビゲーションの書式と不動点修飾子**:
  - **基本書式**: `起点参照 -> ターゲットクラス名 [リレーション番号.'意味的フレーズ' 修飾kw WHERE 空間制約式]`
  - **`TARGET` キーワード**: 各ホップの局所 `WHERE` 句において「いまアローの先端が指し示している対向インスタンス」を一意に指す特権的識別記号（左辺は `TARGET.特徴値名` の形式をとる）。
  - **不動点修飾キーワード（`flux` / `root` / `leaf`）**: 反射推移閉包における最小不動点・余極限修飾子であり、**`flux`** は順方向極限の極大元 1 つを抽出、**`root`** は逆方向極限の極小元 1 つを抽出、**`leaf`** はツリー全分枝の余極限として子アローを持たない全末端葉ノード集合を \(\mathrm{Set}(A)\) として一括抽出する。
- **圏論的数学形式（多段基本プロセスの代数的合成）**:
  各ホップの制限付き関係射を連結した単一の大域的引き戻し合成射として一意に定式化される。
  \[\mathrm{navigate}_{\mathrm{multi}} = \mathcal{F}'(r_n \ \text{restricted by} \ \chi_n) \circ \dots \circ \mathcal{F}'(r_2 \ \text{restricted by} \ \chi_2) \circ \mathcal{F}'(r_1 \ \text{restricted by} \ \chi_1)\]

---

### ⑨ データフローの作成（Variable Assignment）
- **インプット（入力資源）**:
  右辺の評価によって生成された、任意のデータフロー許容型（静的データ型 \(\mathcal{D}_{\mathrm{static}}\) の 1〜7、または動的拡張型 \(\mathcal{D}_{\mathrm{dynamic}}\) の \(\mathrm{Ref}(A),\, \mathrm{Set}(A)\)）に属する資源。
- **アウトプット（出力資源）**:
  なし（左辺の変数名を持つ実線データフローワイヤーの確立。終対象 1 への脱落）。
- **New OAL シンタックス**:
  ```text
  // 1. スカラー値・特徴値（静的データ型）のデータフロー作成
  assign currentAge = uniqueRef.Age;

  // 2. インスタンス参照（動的拡張型）のデータフロー作成
  assign empRef = selectOneResult;

  // 3. インスタンスセット（動的拡張型）のデータフロー作成
  assign activeEmps = selectManyResult;
  ```
- **圏論的数学形式（データフローワイヤーの命名と即時型ガード）**:
  手続き型言語のような破壊的メモリ書き込みではなく、右辺の出力資源を後続入力へ中継する実線ワイヤーに静的単一代入（SSA）の一意な識別名を束縛する操作である。左辺の型と右辺の型が 1 ミリでも一致しない場合、型ガードにより即座に始対象 $0$（空空間）へと自己崩壊する。

### ⑩ 算術代数演算（Arithmetic Operation）
- **インプット（入力資源）**:
  対称モノイドデータフロー圏 \(\mathcal{DF}\) のワイヤー上を流れる、2 つの資源（スカラー完備対象 \(\mathcal{D}_{\mathrm{Scalar}}\)、外部実体射影対象 \(\mathcal{D}_{\mathrm{Ext}}\) である文字列型・日時型、あるいは日時間隔型 \(\mathrm{TimeSpan}\)）のテンソル積 \(\otimes\)。または単項演算における単一のデータ資源ワイヤー。
- **アウトプット（出力資源）**:
  演算結果を乗せて後続プロセスへと流す、ただ 1 つのデータフロー許容資源（ワイヤー）。
- **New OAL シンタックス**:
  ```text
  // 1. スカラー・二項代数演算
  result = operandA + operandB; // 加算（実数混在時は実数へ稠密化）
  result = operandA - operandB; // 減算
  result = operandA * operandB; // 乗算
  result = operandA / operandB; // 除算（ゼロ除算は空間崩壊）
  resultInt = operandA % operandB; // 剰余算（整数限定・ユークリッド一意拘束）

  // 2. 外部実体代替演算（シンタックスシュガー）
  fullName = "Knowledge" + "Experience"; // 文字列の結合（加算のみ許容）
  assign durationSpan = endDateTime - startDateTime;   // 日時 - 日時 = 日時間隔
  assign futureDateTime = currentDateTime + durationSpan; // 日時 + 日時間隔 = 日時
  assign remainingSpan = durationSpan - gapSpan;        // 日時間隔 - 日時間隔 = 日時間隔

  // 3. 単項代数演算
  activeCount = cardinality activeEmps; // 集合の濃度計量
  negativeValue = - positiveValue;      // 符号反転（加法逆元への写像）
  ```
- **圏論的数学形式（代数構造の境界・外部実体代替・アフィン時間代数）**:
  1. **整数と実数の混在時における「稠密化（実数型への収束）」**:
     二項演算（`+`, `-`, `*`, `/`）において整数（\(\mathbb{Z}\)）と実数（\(\mathbb{R}\)）が混在する場合、包含随伴射による型引き上げにより稠密な実数型 \(\mathbb{R}\) へと出力が一意に揃えられる。
  2. **ゼロ除算における即時空間崩壊**:
     除算（`/`）および剰余算（`%`）において右辺（分母・除数）に資源 0 が入力された瞬間、代数射の引き戻し（Pullback）が破綻し、トポス内部論理における始対象 0（空空間）へと即座に自己崩壊する（アクション記述自体の不正性の自己証明）。
  3. **剰余算（`%`）における整数制約とユークリッド除法**:
     入力される 2 つの資源がともに整数型（\(\mathbb{Z}\)）であることを強制し、負数が含まれる場合もユークリッド除法の幾何学的制約（\(a = b \times q + r \quad \text{s.t.} \quad 0 \le r < \lvert b \rvert\)）によって非負整数空間へ一意に引き戻される。
  4. **外部実体（`STR`, `TIM`）マッピングとアフィン時間代数**:
     文字列の連結（`+`）および日時（`DateTime`）・日時間隔（`TimeSpan`）のアフィン時間代数（\(\mathrm{DateTime} - \mathrm{DateTime} \to \mathrm{TimeSpan}\)、\(\mathrm{DateTime} \pm \mathrm{TimeSpan} \to \mathrm{DateTime}\)、\(\mathrm{TimeSpan} \pm \mathrm{TimeSpan} \to \mathrm{TimeSpan}\)）は外部実体関数への代替マッピング（シンタックスシュガー）として拘束され、文字列の減算や日時同士の加算など不正な組み合わせは即座に始対象 0 へ崩壊する。
  5. **単項代数演算（`cardinality`, 単項 `-`）**:
     `cardinality` は集合 \(\mathrm{Set}(A)\) の濃度を整数圏 \(\mathbb{Z}\) へ射影し（空集合の場合は 0 を出力）、単項 `-` はスカラー型 \(\mathcal{D}_{\mathrm{Scalar}}\) の加法逆元を割り当てる。

---

### ⑪ 論理比較演算（Logical Evaluation）
- **インプット（入力資源）**:
  二項演算の場合は、同じデータ型ソートに属する 2 つの資源（スカラー値 \(\mathcal{D}_{\mathrm{Scalar}}\)、文字列型・日時型 \(\mathcal{D}_{\mathrm{Ext}}\)、あるいは真偽値空間 Ω の元）のテンソル積 \(\otimes\)。単項演算の場合は、真偽値空間 Ω の単一のデータ資源ワイヤー。
- **アウトプット（出力資源）**:
  評価結果を乗せて後続（`if` の分岐や `where` の空間切り出し）へ流す、部分対象分類子 \(\Omega = \{\mathrm{True}, \mathrm{False}\}\) のただ 1 つのデータ資源。
- **New OAL シンタックス**:
  ```text
  // 1. スカラーおよび外部実体（文字列・日時）の比較評価
  isMatch = (TARGET.name == "Ohta");
  isSenior = (TARGET.age >= 60);
  isFuture = (TARGET.birthDate > 1990/01/01); // 時間軸順序の評価

  // 2. 真偽値型（BOOLEAN）変数同士の二項論理代数
  isValidCondition = (boolA and boolB); // または &&
  isAllowed = (boolA or boolB);         // または ||

  // 3. 単項論理反転
  isNotActive = not uniqueRef.IsActive; // または !
  ```
- **圏論的数学形式（部分対象分類子への射影・順序トポロジー・完備束代数）**:
  1. **外部実体順序トポロジーの代替マッピング**:
     文字列型および日時型の順序比較演算子（`>`, `>=`, `<`, `<=`）は、外部実体 \(\mathcal{EE}_{\mathrm{String}}\) の「辞書順トポロジー（Lexicographical Order）」および \(\mathcal{EE}_{\mathrm{Time}}\) の「時間軸順序トポロジー（Chronological Order）」を評価する外部実体関数への代替表記である。
  2. **真偽値（`BOOLEAN`）の完備束代数**:
     部分対象分類子 Ω が内包する完備ブール代数に基づき、`and` は交わり（Meet: \(\wedge\)）、`or` は結び（Join: \(\vee\)）、`not` は直交補元（Complement: \(\neg\)）を出力する。
  3. **型不整合における即時空間崩壊（ゼロ除算同等性）**:
     左辺と右辺のデータ型ソートが一致しない比較（例：整数と文字列の比較）は組成不可能となり、ゼロ除算と同等に始対象 0 へと即座に自己崩壊する。

---

### ⑫ 内部論理選択（If / Else If / Else）
- **インプット（入力資源）**:
  判定基準となる真偽値資源（\(\Omega = \{\mathrm{True}, \mathrm{False}\}\)）と、分岐以前のデータフロー宇宙から流れ込むデータ資源のワイヤー X。
- **アウトプット（出力資源）**:
  各ブロックのアクションモデルを通過し、最終的に等式論理として一意に束ねられた合流先状態空間 Y への単一のデータフローワイヤー。
- **New OAL シンタックス**:
  ```text
  if (cond0)
    // IFブロックのアクションモデル f
  elif (cond1)
    // ELIFブロックのアクションモデル g
  else
    // ELSEブロックのアクションモデル h
  end if;
  ```
- **圏論的数学形式（プリズム空間分割と余積合成作用素）**:
  手続き型言語のような制御フローによる強制ジャンプではなく、条件位相に応じて入力空間 X を排他的部分空間へ分裂させる余積分解と、合流点における普遍射 \([f, g, h]\) の一斉評価として定式化される。
  \[X \longrightarrow X_{\mathrm{cond0}} \amalg X_{\mathrm{cond1}} \amalg X_{\mathrm{else}}, \qquad [f, g, h] : X_{\mathrm{cond0}} \amalg X_{\mathrm{cond1}} \amalg X_{\mathrm{else}} \longrightarrow Y\]
  非選択ブロックのワイヤーには線形論理の制約により流れるデータ資源量が物理的にゼロ（始対象 0）となるため、該当ブロック内のバブルは実行拒絶ではなく「入力資源量 0 による幾何学的減衰消滅」として静かに処理される。

---

### ⑬ 集合全域並行評価（For Each Loop）
- **インプット（入力資源）**:
  空間探索部品（⑦または⑧）などから出力されたインスタンスセット型 \(\mathrm{Set}(A)\) のデータ資源、および内部ブロックに記述されたアクション射 f。
- **アウトプット（出力資源）**:
  なし（各要素に対する並行データフローの創発実行。終対象 1 への脱落）。
- **New OAL シンタックス**:
  ```text
  for each employee in activeEmps
    // 内部ブロックのアクションモデル f
  end for;
  ```
- **圏論的数学形式（集合の直和展開と同時並行創発）**:
  手続き型プログラミングのようなインデックスをインクリメントする直列ループではなく、集合の現在状態 \(A_{\mathrm{set}} = \{a_1, a_2, \dots, a_n\}\) の要素数に応じた余極限展開により、同一形状の独立したデータフロー宇宙を n 個同時に並列創発させる直和射として定式化される。
  \[X_{\mathrm{total}} \cong \coprod_{i=1}^n \mathrm{Ref}(a_i), \qquad \coprod_{i=1}^n f_i : \coprod_{i=1}^n \mathrm{Ref}(a_i) \longrightarrow \coprod_{i=1}^n Y_i\]
  入力された集合が空集合（始対象 0：要素数 n = 0）である場合は総資源量がゼロとなり、幾何学的減衰によって静かに閉じる。

---

### ⑭ 事象の生起（Event Generation）
- **インプット（入力資源）**:
  状態モデルで定義されたイベント識別ラベル、事象付随データ（Supplemental Data）のテンソル積 \(\bigotimes T_{\mathrm{args}}\)、および宛先（既存インスタンス \(\mathrm{Ref}(B)\)、自分自身 `SELF`、生成用クラス記号 `creator`、遅延指定時の `TimeSpan` または `DateTime`）。
- **アウトプット（出力資源）**:
  なし（宛先インスタンスの固有時キューへの事象パルスの射影。終対象 1 への脱落）。
- **New OAL シンタックス**:
  ```text
  // 1. 任意のインスタンスへの即時イベント送信
  generate ClassKL::EventLabel(arg0: val0) to uniqueRef;

  // 2. 自分自身（SELF）への即時イベント送信
  generate ClassKL::EventLabel(arg0: val0) to SELF;

  // 3. クラスキーレター（生成イベント）への即時イベント送信
  generate ClassKL::EventLabel(arg0: val0) to creator;

  // 4. 遅延イベントの送信（日時間隔型 TimeSpan による相対時間指定）
  generate ClassKL::EventLabel() to uniqueRef delay durationSpan;

  // 5. 遅延イベントの送信（日時型 DateTime による絶対日時指定）
  generate ClassKL::EventLabel() to uniqueRef at targetDateTime;
  ```
- **圏論的数学形式（固有時キュー半順序への事象射影と局所因果律）**:
  同期的な関数呼び出しではなく、生成された事象パルスを宛先インスタンス b が保持する固有時キュー半順序集合 \(\mathcal{E}_b = \langle E_b, \le_b \rangle\) へ射影する操作である。
  1. **既存インスタンス（`to uniqueRef`）および `to SELF`**:
     宛先インスタンス b の局所キュー \(\mathcal{E}_b\) に事象が追加される。普遍的実行セマンティクス（公理 E-2, E-3）に基づき、自分自身宛ての事象（`to SELF`）は外部事象より最優先で処理され、同一送信元からの FIFO 順序（\(\le_b\)）が厳密に保存される。また、互いに事象をやり取りしない独立したインスタンス間の処理順序は空間的に分離されており、対称モノイド圏 \(\mathcal{DF}\) の並列交換性（ダイヤモンド合流性）により実行順序に関わらず一意の到達状態へと収束する。
  2. **生成イベント（`to creator`）**:
     概念クラス B の未顕現始点空間へ事象パルスが打ち込まれ、①「実体の顕現（`CREATE`）」を自動起動して、新しく誕生した個体 \(b_{\mathrm{new}}\) の初期遷移を駆動する。
  3. **遅延イベント（`delay` / `at`）**:
     外部実体 \(\mathcal{EE}_{\mathrm{Time}}\) の時間軸境界条件に到達した瞬間に、引き戻しの反転パルスとして宛先インスタンスの局所キュー \(\mathcal{E}_b\) 上に顕現する。

---

### ⑮ 出力フローの終端と等式固定（Return / Property Assignment）
- **(a) 関数の出力終端（Return）**:
  Class Function および Domain Function のシグネチャで定義された出力静的データ型（\(\mathcal{D}_{\mathrm{static}}\)）へ収束値を引き渡す終端射（`return expr;`）。
- **(b) 数理特徴値の自己等式固定（Property Assignment）**:
  Mathematical Property の参照時評価において、`return` という手続き的表現を排し、`SELF.[数理特徴値名] = expr;` の形式で自分自身の属性値を宣言的に等式固定する自己代入終端射。

---

### ⑯ 外部実体関数の実行（External Entity Function）
- **インプット（入力資源）**:
  自ドメイン内の意味の場の観点から厳密に明示された、入力データの名前と**静的データ型（\(\mathcal{D}_{\mathrm{static}}\)）のみ**のテンソル積（\(\otimes\)）。
- **アウトプット（出力資源）**:
  最大で 1 つの明示された静的データ型 \(T_{\mathrm{out}} \in \mathcal{D}_{\mathrm{static}}\)（または出力なしの終対象 1）。
- **New OAL シンタックス**:
  ```text
  // 1. 出力（戻り値）を伴う外部実体関数の実行
  assign encryptedData = CRYPTO::encrypt(plainText: inputString, key: secretKey);

  // 2. 出力なし（終対象 1）の外部実体関数の実行
  LOG::write_entry(message: "Process Completed", level: 3);
  ```
- **圏論的数学形式（非透過インターフェースと状態不変の原則）**:
  自ドメインの外側に実在する自律宇宙と自ドメインのデータフロー圏 \(\mathcal{DF}\) を接続する**非透過（ブラックボックス）対称モノイド射**として定義される。
  \[f_{\mathcal{EE}} : \bigotimes_{i=1}^n T_{\mathrm{in}, i} \longrightarrow T_{\mathrm{out}} \quad (\text{or } 1) \qquad (T_{\mathrm{in}, i},\; T_{\mathrm{out}} \in \mathcal{D}_{\mathrm{static}})\]
  1. **直接的状態変容の完全禁止（状態不変）**:
     \(f_{\mathcal{EE}}\) 自体は外部宇宙へのブラックボックス射であり、自ドメインの現在のインスタンス関手 \(\mathcal{F}'\) を直接変更する力は完全に遮断される。入力型がシグネチャと一致しない場合は型ガードにより即座に始対象 0 へ崩壊する。
  2. **出力資源を介した間接的な随伴共鳴**:
     本部品が出力した静的データ資源ワイヤーが自ドメイン内の後続操作部品（`ASSIGN`, `RELATE`, `GENERATE` 等）へ流れ込むことで間接的に状態が更新され、並立する意味の場同士を結ぶブリッジ・アスペクト圏 \(\mathfrak{B}\) を介した連動・共鳴を引き起こす。

---

## 4. 標準外部実体（`STR`, `TIM`）

あらゆる意味の場の概念モデルを作成する際、文字列と日時は普遍的に扱われる事項である。基本的な立場としては、あらゆる外部実体（External Entity）のインターフェース定義はモデル記述対象の意味の場からの観点でモデラーが規定するが、これら 2 つに限っては標準外部実体としてアクション言語（New OAL）の基底に組み込まれている。

### ① 文字列外部実体（Name: String / KeyLett: `STR`）
本外部実体は、自由モノイドが織りなす無限の記号列空間 \(\mathcal{EE}_{\mathrm{String}}\)（\(\Sigma^*\)）を統治する自律宇宙であり、静的データ型 `STRING` がバインドされる。

1. **等価比較（`equal`）**
   - シグネチャ: \(\mathrm{equal} : \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \Omega\)（代替演算子: `==`）
   - 数理形式: 2 つの記号列の完全な一致を評価し、部分対象分類子 \(\Omega\) の元を返す。
2. **非等価比較（`not_equal`）**
   - シグネチャ: \(\mathrm{not\_equal} : \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \Omega\)（代替演算子: `!=`）
   - 数理形式: 完全一致の直交補元（否定）を評価する。
3. **辞書順順序比較（`compare`）**
   - シグネチャ: \(\mathrm{compare} : \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \Omega\)（代替演算子: `<`, `<=`, `>`, `>=`）
   - 数理形式: \(\mathcal{EE}_{\mathrm{String}}\) が内包する「辞書順トポロジー（Lexicographical Order）」の全順序関係に基づき、記号列の前後関係を評価する。
4. **文字列連結（`concat`）**
   - シグネチャ: \(\mathrm{concat} : \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \mathrm{STRING}\)（代替演算子: `+`）
   - 数理形式: 2 つの記号列を結合させた自由モノイドの元を創発する（減算・乗算・除算などの不正演算は始対象 \(0\) へ崩壊する）。
5. **部分文字列抽出（`substring`）**
   - シグネチャ: \(\mathrm{substring} : \mathrm{STRING} \otimes \mathcal{D}_{\mathrm{Scalar}}(\mathrm{Integer}) \otimes \mathcal{D}_{\mathrm{Scalar}}(\mathrm{Integer}) \longrightarrow \mathrm{STRING}\)
   - OAL表現: `STR::substring(target: string, offset: int, length: int)`
   - 数理形式: 指定された開始位置と長さのファイバー制限に従い、対象文字列から部分空間を切り出して引き戻す（範囲外指定は始対象 \(0\) へ崩壊）。
6. **パターン合致位置検索（`index_of`）**
   - シグネチャ: \(\mathrm{index\_of} : \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \mathcal{D}_{\mathrm{Scalar}}(\mathrm{Integer})\)
   - OAL表現: `STR::index_of(target: string, pattern: string)`
   - 数理形式: 指定パターンが最初に交差する開始インデックス（整数値）を返す（存在しない場合は `-1` を返す）。
7. **文字列置換（`replace`）**
   - シグネチャ: \(\mathrm{replace} : \mathrm{STRING} \otimes \mathrm{STRING} \otimes \mathrm{STRING} \longrightarrow \mathrm{STRING}\)
   - OAL表現: `STR::replace(target: string, old: string, new: string)`
   - 数理形式: 対象文字列から特定パターン部分を切り離し（余押し出し）、新しい記号列を等式結合して構成する。
8. **文字列長計量（`length`）**
   - シグネチャ: \(\mathrm{length} : \mathrm{STRING} \longrightarrow \mathcal{D}_{\mathrm{Scalar}}(\mathrm{Integer})\)
   - OAL表現: `STR::length(target: string)`
   - 数理形式: 記号列の全域サイズ（濃度）を計量し、非負整数値を導出する。

---

### ② 日時外部実体（Name: Datetime / KeyLett: `TIM`）
本外部実体は、時間軸の幾何学的順序とアフィン時間代数を統治する自律宇宙 \(\mathcal{EE}_{\mathrm{Time}}\) であり、静的データ型 `DATETIME`（時間点の位置）および `TIMESPAN`（時間の長さベクトル）の 2 つがバインドされる。

1. **等価・不等比較（`equal` / `not_equal`）**
   - シグネチャ: \(\mathrm{equal} : \mathrm{DATETIME} \otimes \mathrm{DATETIME} \longrightarrow \Omega\)（代替演算子: `==`, `!=`）
   - 数理形式: 時間軸上における絶対位置の一致・不一致を評価する。
2. **時間軸順序比較（`compare`）**
   - シグネチャ: \(\mathrm{compare} : \mathrm{DATETIME} \otimes \mathrm{DATETIME} \longrightarrow \Omega\)（代替演算子: `<`, `<=`, `>`, `>=`）
   - 数理形式: \(\mathcal{EE}_{\mathrm{Time}}\) が持つ一方向の「時間軸順序トポロジー（Chronological Order）」に基づき、過去・未来の前後性を評価する。
3. **時間差分計量（`duration`）**
   - シグネチャ: \(\mathrm{duration} : \mathrm{DATETIME} \otimes \mathrm{DATETIME} \longrightarrow \mathrm{TIMESPAN}\)（代替演算子: `-`、すなわち \(\mathrm{DateTime} - \mathrm{DateTime} \to \mathrm{TimeSpan}\)）
   - 数理形式: アフィン空間の 2 つの「点」の差から、その間を結ぶ時間ベクトル（長さ）を創発する。
4. **時間ベクトル合成（`add_span` / `subtract_span`）**
   - シグネチャ: \(\mathrm{add\_span} : \mathrm{DATETIME} \otimes \mathrm{TIMESPAN} \longrightarrow \mathrm{DATETIME}\)（代替演算子: `+`, `-`、すなわち \(\mathrm{DateTime} \pm \mathrm{TimeSpan} \to \mathrm{DateTime}\)）
   - 数理形式: 基準となる時間点に対し、指定された時間ベクトル分だけ進んだ、あるいは遡った一意の時間点を創発する。
5. **間隔同士の合成（`combine_span`）**
   - シグネチャ: \(\mathrm{combine\_span} : \mathrm{TIMESPAN} \otimes \mathrm{TIMESPAN} \longrightarrow \mathrm{TIMESPAN}\)（代替演算子: `+`, `-`、すなわち \(\mathrm{TimeSpan} \pm \mathrm{TimeSpan} \to \mathrm{TimeSpan}\)）
   - 数理形式: 時間ベクトル空間の内部で閉じられた長さの合成を遂行する（これ以外の組み合わせ、たとえば日時同士の加算は始対象 \(0\) へ崩壊する）。
6. **日時要素からの `DATETIME` 創発（`create_datetime`）**
   - シグネチャ: \(\mathrm{create\_datetime} : \mathbb{N}^{\otimes 8} \longrightarrow \mathrm{DATETIME}\)
   - OAL表現: `TIM::create_datetime(year: int, month: int, day: int, hour: int, minute: int, second: int, millisecond: int, microsecond: int)`
   - 数理形式: 自然数で指定された暦・時刻要素から時間宇宙の座標における一意な時間点を合成する。
7. **日時要素の個別抽出（`get_year` 〜 `get_microsecond`）**
   - OAL表現: `TIM::get_year(target: datetime)` / `get_month` / `get_day` / `get_hour` / `get_minute` / `get_second` / `get_millisecond` / `get_microsecond`（出力はいずれも \(\mathbb{N}\)）
   - 数理形式: 入力された `DATETIME` 型の時間点から、各時間単位の自然数値を引き戻し（プロジェクション）て抽出する。
   - **型ガードと不正暦日の即時崩壊**: `create_datetime` 等において指定された引数が暦・時刻の定義域（例：`month = 13`、`minute = 66`、存在しない閏日など）を 1 ミリでも超過・破綻させた場合、ゼロ除算と全く等価にトポス内部論理の始対象 \(0\)（空空間）へと即座に自己崩壊する。

---

## 5. 基本部品の直交独立性・二段階整合性検証・数理的特異点（始対象 $0$ への崩壊）

本仕様書に列記される 16 種の基本プロセス部品は相互に完全に独立・直交した単一の幾何学的作用素（射）であり、部品内部に個別の手続き的事前バリデーションを持たない。エントリアクション（およびドメインファンクション）の実行は、初期状態関手 \(\mathcal{F}_n\) から最終状態関手 \(\mathcal{F}_{n+1}\) へと至る**過渡的状態関手の連鎖（\(\mathcal{F}_n \to \mathcal{F}' \to \mathcal{F}'' \to \cdots \to \mathcal{F}_{n+1}\)）**として進行し、以下の**二段階整合性検証（Paper 2 公理 3.1）**によって全域的に規律される。

1. **実行時点の過渡的状態関手 \(\mathcal{F}'\) の参照**:
   状態を入力として読み取る部品（③ `ReadProperty`, ⑦ `Select From Instances`, ⑧ `Select Related By` 等）は、アクション開始前の凍結された初期状態 \(\mathcal{F}_n\) ではなく、**当該部品が駆動されるまさにその時点の過渡的状態関手 \(\mathcal{F}'\)** をそのまま評価する（これにより、現実世界で生起する処理途上の一時的な不整合や資源競合・デッドロックのメカニズムをも隠蔽することなく記述・検証可能となる）。
2. **第一段階：即時型ガード崩壊（局所特異点）**:
   実行途上であっても、数理的・論理的に成立し得ない局所特異点に衝突した瞬間、合成射は組成不可能となりトポス内部論理の**始対象 \(0\)（空空間）**へと即座に自己崩壊する。
3. **第二段階：状態確定時の大域的整合性保証（Run-to-Completion）**:
   過渡状態 \(\mathcal{F}'\) における一時的な CIM 制約未充足（`DELETE` や `UNRELATE` 直後の宙ぶらりん状態等）はアクション途上では正当に許容され、エントリアクション全体の完了時（状態確定時）に最終関手 \(\mathcal{F}_{n+1} \in \mathrm{Valid}(\mathcal{C})\) が商 2-圏 \(\mathcal{C}\) のすべての公理を充足することをもって正当な遷移として確定する。

### 【モデルの不正性を自己証明する代表的特異点】
1. **分母を 0 とした算術プロセス（ゼロ除算）**:
   除算（`/`）や剰余算（`%`）において右辺のデータフローワイヤーに資源 `0` が入力された瞬間、代数射の引き戻しが破綻し始対象 \(0\) へ崩壊する。
2. **固有データ型および外部実体の境界超過・型不整合**:
   値域制限スカラー型・内因性列挙型（\(\mathcal{D}_{\mathrm{Enum-Int}}\)）・外部実体（`TIM` 等）の定義域境界を 1 ミリでも超えた場合、あるいは異なるデータ型ソート同士を比較した場合、ゼロ除算と同等に始対象 \(0\) へ崩壊する。
3. **識別子単射性・対角線埋没・媒介モノ射拘束の違反**:
   識別子（\(\alpha_I\)）の重複割り当て、自己ループ \((a, a)\) の生成（対角線埋没）、`select one` における対象不在、および関連クラス媒介射 \(\langle p_A, p_B \rangle\) の二重結合違反（使用中の関連インスタンスの使い回し）は、発生した瞬間に始対象 \(0\) へ崩壊する。

---

## 6. 高次ブリッジおよびアスペクト的意味の場の論理演算子（Paper 3 準拠仕様）

並立する複数の実質的意味の場（\(\mathcal{C}_{\mathrm{SUB}}\)）同士を連動させる「意味の場としてのブリッジ \(\mathcal{B}\)」（Paper 3 第2章）、および概念モデリングの形式そのもの（\(\mathcal{C}_{\mathrm{FORM}}\)）を個体として扱い境界条件を制限直積（\(\times_{\mathcal{C}_{\mathrm{FORM}}}\)）で付与する「アスペクト的意味の場 \(\mathcal{M}_{\mathrm{Aspect}}\)」（Paper 3 第3章）においては、前章までの 16 種の基本プロセス部品に加え、場と場のあいだの因果伝播と拘束を宣言する 3 種の**高次ブリッジ演算子（`=>`, `<=>`, `REQUIRE`）**が定義される。

### 非透過性の原則とブリッジ内部の接続ポート
並立する意味の場同士は互いの内部クラスや内部関連構造を直接参照・操作することができない（非透過性の原則）。したがって、ブリッジ \(\mathcal{B}\) の内部には対向ドメインの公開境界のみを映し出す**プロジェクションクラス（\(P_A, P_B\)）**と、意味的フレーズを持たない純粋な構造対応射としての**ファンクター（\(F_k : P_A \leftrightarrow P_B\)）**、および対応関連クラス（\(R_{AB}\)）が定義され、並立する意味の場とは**公開事象（\(\mathcal{E}^{\mathrm{public}}\)）**と**ドメインファンクション（\(F_{\mathrm{dom}}\)）**という「状態の内包（Intension）」の射影ポートのみを介して接続される。

---

### (1) 一方向因果伝播演算子（`=>`：Causal Propagation）
- **インプット（入力資源）**:
  - 左辺：変換元・駆動側の実質的意味の場 \(\mathcal{M}_1\) におけるプロジェクションクラス \(P_A\) の公開事象発生（\(\mathcal{E}_1^{\mathrm{public}}\)）または状態到達トリガー。
  - 右辺：ファンクター \(F_k : P_A \leftrightarrow P_B\) で結ばれた対向側 \(\mathcal{M}_2\) のプロジェクションクラス \(P_B\) に対して、公開事象の送信またはドメインファンクション（\(F_{\mathrm{dom}, 2}\)）の駆動を行う複合アクションブロック \(\{\dots\}\)。
- **アウトプット（出力資源）**:
  なし（並立する意味の場間、または形式から変換先状態への一方向因果射の確立）。
- **New OAL シンタックス（ブリッジ仕様記述構文）**:
  ```text
  // 1. 並立する意味の場間での公開事象・ドメインファンクションの因果伝播（ヨコのブリッジ）
  [P_Sensor].TempUpdated(tempVal) across F1 => {
      DigitalTwinDomain::update_temperature(id: TARGET.twinId, value: tempVal);
  }

  // 2. 消滅公開事象の伝播による対向ドメイン側の公開事象駆動
  [P_Member].MemberDeleted() across F2 => {
      generate Account::Deactivate() to TARGET;
  }
  ```
- **圏論的数学形式**:
  \(\mathcal{M}_1\) 側の公開境界に立ち現れた事象・状態変化（状態の内包）をトリガーとして、ファンクター \(F_k\) で対応づけられた \(\mathcal{M}_2\) 側の公開事象またはドメインファンクションを因果的に駆動する射（\(\mathcal{E}_1^{\mathrm{public}} \Rightarrow \mathcal{E}_2^{\mathrm{public}} / F_{\mathrm{dom}, 2}\)）である。また、アスペクト的意味の場 \(\mathcal{M}_{\mathrm{Aspect}}\) の境界条件のもとで変換元形式 \(\Phi_{\mathrm{Src}} \in \mathrm{Valid}(\mathcal{C}_{\mathrm{FORM}})\) を変換先スキーマ \(\mathcal{C}_{\mathrm{Targ}}\) の状態へと構成する構造変換（Transformation）も、本質的にこの一方向作用素の次元転換として定式化される。

---

### (2) 双方向強制同期演算子（`<=>`：Forced Bidirectional Synchronization）
- **インプット（入力資源）**:
  並立する 2 つの意味の場 \(\mathcal{M}_1\) と \(\mathcal{M}_2\) のプロジェクションクラス（\(P_A, P_B\)）を結ぶ多重度 `1` のファンクター \(F_k : P_A \leftrightarrow P_B\) 上において、恒常的に一致させるべき**公開ドメインファンクションの出力（状態の内包）**または**公開事象による状態遷移ペア**。
- **アウトプット（出力資源）**:
  なし（同一の原子因果ステップ内での双方向リアルタイム強制同期の確立）。
- **New OAL シンタックス（ブリッジ仕様記述構文）**:
  ```text
  // 1. ドメインファンクションが射影する状態の内包（温度値）の双方向強制同期
  [P_Sensor].get_temperature() <=> [P_DigitalTwin].get_current_temp() across F1;

  // 2. ファンクター F3 によって結ばれた個体存在・状態遷移の双方向強制同期
  [P_PhysicalValve].StateChanged <=> [P_ControlModel].StateChanged across F3;
  ```
- **圏論的数学形式（両側スキーマ保存則と同型拘束）**:
  ファンクター \(F_k : P_A \leftrightarrow P_B\) の両端多重度 `1` と結合し、\(\mathcal{M}_1\) 側の状態変化と \(\mathcal{M}_2\) 側の状態変化が**同一の原子因果ステップ（Run-to-Completion）内で双方向に強制一致すること**を要求する同型拘束である（自然変換レベルの等式バインド）。
  \[\mathcal{F}_1^{\mathrm{intension}}(a) \equiv \mathcal{F}_2^{\mathrm{intension}}(b) \qquad \left((a, b) \in \mathcal{F}_{\mathcal{B}}(R_{AB})\right)\]
  両側スキーマ保存則（Paper 3 公理 2.1）に基づき、一方の場の更新が他方のスキーマ制約に反して実行できない場合、系全体がトポス内部論理の**始対象 \(0\)（空空間・構造破綻）**へと即座に崩壊する。

---

### (3) 境界不変条件演算子（`REQUIRE`：Cross-Field Invariant Constraint）
- **インプット（入力資源）**:
  1. **並立ブリッジにおける `REQUIRE`**: ファンクター \(F_k\) で対応づけられたペア \((a, b) \in \mathcal{F}_{\mathcal{B}}(R_{AB})\) のあいだで、双方のドメインファンクションから射影される状態の内包が満たすべき不変論理式。
  2. **アスペクト的意味の場における `REQUIRE`**: 形式圏 \(\mathcal{C}_{\mathrm{FORM}}\) 上にプロジェクションされた形式個体（クラス・多重度・状態・遷移）に対して、アスペクト的意味の場 \(\mathcal{M}_{\mathrm{Aspect}}\) が課す境界条件制約式。
- **アウトプット（出力資源）**:
  なし（引き戻し極限による不変条件・境界条件の強制）。
- **New OAL シンタックス（ブリッジおよびアスペクト仕様記述構文）**:
  ```text
  // 1. 並立する意味の場間の境界不変条件（熱力学の場と液体の場の相転移閾値）
  REQUIRE [P_LiquidWater].is_active() => ([P_Thermo].get_celsius() > 0.0) across F_Phase;

  // 2. アスペクト的意味の場（形式圏 C_FORM への言及）による境界条件制約
  REQUIRE cardinality(C_FORM::Class[KeyLett == "EMP"].instances) <= 100;
  REQUIRE C_FORM::Relationship[Number == "R1"].multiplicity == MULTIPLICITY_1;
  ```
- **圏論的数学形式（引き戻し制約と始対象 $0$ への崩壊境界）**:
  ブリッジおよびアスペクト結合ブリッジにおいて、接続された実質的意味の場とアスペクト的意味の場の状態組が満たすべき引き戻し（ファイバー積 $\mathcal{M}_{\mathrm{Sub}} \times_{\mathcal{C}_{\mathrm{FORM}}} \mathcal{M}_{\mathrm{Aspect}}$）の不変条件を宣言する高次拘束である。
  $$\mathcal{F}_1 \in \mathrm{Valid}(\mathcal{C}_1) \;\wedge\; \mathcal{F}_{\mathcal{B}} \in \mathrm{Valid}(\mathcal{C}_{\mathrm{Bridge}}) \;\wedge\; \mathcal{F}_2 \in \mathrm{Valid}(\mathcal{C}_2) \;\wedge\; \mathrm{REQUIRE}(\mathcal{F}_1, \mathcal{F}_{\mathcal{B}}, \mathcal{F}_2) = \mathrm{True}$$
  実行軌道においてこの不変条件が 1 ミリでも破られた瞬間（たとえば温度が $0^\circ\mathrm{C}$ を下回った相転移閾値や、非機能要件・リソース上限の突破）、該当する意味の場のインスタンスは引き戻し不成立によりトポス内部論理の**始対象 $0$（空空間）へと即座に自己崩壊**する。

---

## 結び：統合アーキテクチャ $\mathfrak{U}_{\mathrm{OFE}}$ における位置づけ

本仕様書（Version 1.0.0）で規定した 4 大スコープ、16 種の基本プロセス部品、標準外部実体（`STR`, `TIM`）、二段階整合性検証、および高次ブリッジ演算子（`=>`, `<=>`, `REQUIRE`）は、統合圏論アーキテクチャ
$$\mathfrak{U}_{\mathrm{OFE}} \equiv \left(\mathcal{C}_{\mathrm{FORM}},\; \mathcal{C}_{\mathrm{SUB}},\; \mathfrak{B},\; \mathcal{E}_{\mathrm{exec}},\; \mathfrak{T}\right)$$
における動的振る舞いと構造変換の実行文法を過不足なく規定するものである。これにより、単一の意味の場のシミュレーションから、モデルコンパイラによるプラットフォーム変換、さらには自然界の相転移や創発現象の記述に至るまで、すべてが同一の等式論理（New OAL / 対称モノイド圏 $\mathcal{DF}$）のもとで統一的に表現・検証される。
