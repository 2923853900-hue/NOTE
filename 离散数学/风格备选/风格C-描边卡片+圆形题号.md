# 离散数学（2024级本科）A卷逐题解析与知识点讲解

> 依据：试卷 PDF《离散数学(2024级本科)A卷.pdf》（命题时间 2025-06-05）与《期末复习》17 个知识点文件。  
> 图像核对：选择题第 2、4、5、10 题图示，以及解答题、应用题中的带权图，均已按 PDF 页面图像逐项核对。  
> 特别说明：填空题第 3 题题干写 `V={v1,v2,v3,v4,v5}`，但所给邻接矩阵实际是 **4 阶**。以下按矩阵实际阶数（对应 `v1~v4`）计算，答案以矩阵为准。  
> 知识点链接：每道题的“对应知识点”行可直接跳转到 `E:/study/Xerox.Tyrant/离散数学/期末复习/` 中的具体章节；资料夹未收录的模块已如实标注。

---

## 考点地图

| 题号 | 对应模块 | 复习资料索引 |
|---|---|---|
| 一、1；二、4/6；三、2/5；四、3；六、1 | 命题逻辑 / 谓词逻辑 | [01-命题逻辑](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md>)、[02-谓词逻辑](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md>)、[03-证明方法](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/03-证明方法.md>) |
| 一、2/3/10/11；二、8/9；三、4；四、2/4 | 集合论 / 二元关系 / 偏序 | [04-集合论](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/04-集合论.md>)、[05-二元关系](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md>) |
| 一、5；二、2/3/7；三、1/3；四、1；五、1 | 图论 / 树 / 欧拉图 / 匹配 | [11-图论基础](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md>)、[12-欧拉图与哈密顿图](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/12-欧拉图与哈密顿图.md>)、[13-树](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/13-树.md>) |
| 二、5；三、6；五、2；六、2 | 集合计数 / 鸽巢原理 / 期望 | [04-集合论](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/04-集合论.md>)、[07-组合计数基础](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/07-组合计数基础.md>)、[08-容斥原理与鸽巢原理](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/08-容斥原理与鸽巢原理.md>)、[16-离散概率](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/16-离散概率.md>) |
| 一、6；六、3 | 代数结构（半群、群） | 资料夹暂无对应文件（见教材代数结构章节）；[00-复习总纲](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/00-复习总纲与7天计划.md>) 仅有模块索引 |

---

# 一、选择题（每小题 2 分，共 24 分）

## 1. 量词辖域

**对应知识点**：[02-谓词逻辑 · 2. 谓词公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#2-谓词公式>)、[02-谓词逻辑 · 例4 自由变元与约束变元](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#例-4自由变元与约束变元>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
谓词公式 `∀x(P(x)→∃yQ(y))∧R(x)` 中量词 `∀x` 的辖域为（　）。  
A. `∀x(P(x)→∃yQ(y))∧R(x)`　B. `P(x)→∃yQ(y)`　C. `(P(x)→∃yQ(y))∧R(x)`　D. `P(x)→∃yQ(y)` 和 `R(x)`
</div>

</div>

**答案：B**

**解析**：  
量词的辖域是紧跟在量词后面的最小完整公式。原式中 `∀x` 后面只括号到 `P(x)→∃yQ(y)`，合取项 `R(x)` 在括号外，不受 `∀x` 约束，因此 `R(x)` 中的 `x` 是自由变元。`∃y` 的辖域仅为 `Q(y)`。

**知识点讲解**：  
- 量词 `∀x A` / `∃x A` 的作用范围由括号决定。
- 公式中某个变元的**出现**分为约束出现和自由出现；同一个变元**符号**可以在公式中既约束出现又自由出现。
- 判断辖域时，从量词向右找“紧跟的原子公式或括号公式”。

**易错点**：误把整个合取式都当成 `∀x` 的辖域而选 C。括号边界是唯一依据。

**同类例题**：  
公式 `∀x(P(x)∧Q(x))∨R(x)` 中，`∀x` 的辖域是 `P(x)∧Q(x)`，`R(x)` 中的 `x` 自由。

---

## 2. 关系图的性质判定

**对应知识点**：[05-二元关系 · 2. 关系的五大性质](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#2-关系的五大性质核心考点>)、[05-二元关系 · 套路1 判断关系性质](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#套路-1判断关系性质>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
设 `A={1,2,3}`，`R` 为 `A` 上二元关系，关系图只有三个顶点的自环，则 `R` 具有（　）。  
A. 自反、对称、传递　B. 反自反、反对称、传递　C. 自反、对称、反对称、传递　D. 什么性质也没有
</div>

</div>

**答案：C**

**解析**：  
关系图为三个自环，说明 `R={(1,1),(2,2),(3,3)}=I_A`（恒等关系）。  
- 自反：每个 `<x,x>∈R`，成立；
- 对称：自环的逆还是自身，成立；
- 反对称：不存在 `x≠y` 使 `<x,y>` 与 `<y,x>` 同时属于 `R`，成立；
- 传递：`<x,x>` 与 `<x,x>` 仍推出 `<x,x>`，成立。

**知识点讲解**：  
- 自反：所有 `<x,x>` 都在；反自反：所有 `<x,x>` 都不在。
- 对称：有 `<x,y>` 必有 `<y,x>`；反对称：若 `<x,y>` 与 `<y,x>` 都在，则 `x=y`。
- 传递：只要有路径 `xRy, yRz`，就必须有捷径 `xRz`。
- **自环不破坏反对称性**。

**易错点**：把“有自环”误判为“不反对称”。反对称只禁止不同元素之间的双向边。

**同类例题**：  
`R={(1,1),(2,2),(1,2),(2,1)}` 在 `{1,2,3}` 上自反、对称、传递，但不反对称，因为 `1≠2` 却双向相关。

---

## 3. 补成等价关系

**对应知识点**：[05-二元关系 · 1. 等价关系](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#1-等价关系>)、[05-二元关系 · 4. 基本定理](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-基本定理>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`A={a,b,c}`。要使  
`R ∪ {<a,b>,<b,c>,<c,a>,<b,a>} ∪ I_A` 为 `A` 上的等价关系，`R` 应取（　）。  
A. `{<c,a>,<a,c>}`　B. `{<c,b>,<b,a>}`　C. `{<c,a>,<b,a>}`　D. `{<a,c>,<c,b>}`
</div>

</div>

**答案：D**

**解析**：  
已有 `I_A`，所以自反已满足。已有边中：
- `<a,b>` 的反向 `<b,a>` 已有；
- `<b,c>` 的反向 `<c,b>` 缺失；
- `<c,a>` 的反向 `<a,c>` 缺失；
- `<b,a>` 的反向 `<a,b>` 已有。

因此要补 `<c,b>` 和 `<a,c>`。补上后三者之间双向全连通，关系变成全域关系 `A×A`，显然自反、对称、传递，是等价关系。

**知识点讲解**：  
等价关系 ⇔ 自反 + 对称 + 传递。它把集合划分为若干互不相交的等价类。`A` 上的等价关系与 `A` 的划分一一对应。

**易错点**：只补对称边而不回查传递性。本题补完后形成全域关系，传递性自动满足。

**同类例题**：  
在 `{1,2,3}` 上，`{(1,2),(2,3)}∪I_A` 要补成等价关系，需补 `(2,1),(3,2),(1,3),(3,1)`，最终也是全域关系。

---

## 4. 无向图邻接矩阵计数

**对应知识点**：[11-图论基础 · 6. 图的表示](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#6-图的表示>)、[11-图论基础 · 例4 邻接矩阵应用](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#例-4邻接矩阵应用>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
已知无向图 `G` 的邻接矩阵为
</div>

</div>

```text
0 2 1 0
2 0 0 1
1 0 1 1
0 1 1 0
```

则 `G` 有（　）。  
A. 4 点，6 边　B. 5 点，11 边　C. 5 点，6 边　D. 4 点，11 边

**答案：A**

**解析**：  
矩阵为 4 阶，所以顶点数 `n=4`。  
非对角元素之和为：

`(2+1)+(2+1)+(1+1)+(1+1)=10`

每条非对角边在矩阵中出现两次，故普通边数为 `10/2=5`。  
对角线上有一个 `1`，表示 `v3` 上一个自环。  
总边数 `5+1=6`。

**知识点讲解**：  
无向图邻接矩阵中：
- 矩阵阶数 = 顶点数；
- 第 `i` 行元素和 = 顶点 `v_i` 的度数（自环按 2 计）；
- 边数 = 非对角元素和 ÷ 2 + 对角元素和。

**易错点**：把矩阵中的 `2` 只看成一条边；它表示两个顶点间的**两条平行边**。

**同类例题**：  
若 4 阶无向图邻接矩阵对角元素和为 2、非对角元素和为 8，则边数为 `8/2+2=6`。

---

## 5. 强连通图判定

**对应知识点**：[11-图论基础 · 4. 连通性](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#4-连通性>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
下列有向图是强连通图的是（　）。
</div>

</div>

**答案：D**

**解析**：  
选项 D 的外圈方向依次为：右上 → 左上 → 左下 → 右下 → 右上，构成有向回路，任意两点之间都存在有向路径，故强连通。  
A、B、C 中都存在“只能进不能出”的汇点，或存在无法到达其他部分的顶点，不满足任意两点互达。

**知识点讲解**：  
- 强连通：任意两个顶点 `u,v`，既有 `u→v` 的路，也有 `v→u` 的路。
- 有向回路上的顶点彼此强连通。
- 弱连通只是忽略方向后连通，不能推出强连通。

**易错点**：把“底图连通”当成“强连通”。

**同类例题**：  
有向环 `C_n` 加上任意方向一致的弦，仍然是强连通图。

---

## 6. 半群、独异点、群的关系

**对应知识点**：资料夹暂无对应文件（半群、独异点、群属于教材代数结构章节）；可参考 [00-复习总纲 · 文件索引](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/00-复习总纲与7天计划.md#四文件索引>)。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
半群、群及独异点的关系是（　）。  
A. `{独异点}⊂{半群}⊂{群}`　B. `{群}⊂{独异点}⊂{半群}`  
C. `{半群}⊂{群}⊂{独异点}`　D. `{独异点}⊂{群}⊂{半群}`
</div>

</div>

**答案：B**

**解析**：  
- 半群：非空集合 + 封闭且可结合的二元运算；
- 独异点：有单位元的半群；
- 群：每个元素都有逆元的独异点。

因此：群一定是独异点，独异点一定是半群，即 `{群}⊂{独异点}⊂{半群}`。

**知识点讲解**：  
代数结构的包含链：  
`群 ⇒ 独异点 ⇒ 半群 ⇒ 广群`。反向一般不成立。

**易错点**：单位元和逆元是两个不同层级的条件；有单位元不代表有逆元。

**同类例题**：  
`(Z,+)` 是群，当然是独异点和半群；`(Z,−)` 封闭但不满足结合律，连半群都不是。

---

## 7. 命题的判断

**对应知识点**：[01-命题逻辑 · 1. 命题与联结词](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#1-命题与联结词>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
下列语句中是命题的只有（　）。  
A. 请关闭门！　B. 正在下雨吗？　C. `3+5=7`　D. `x+3>0`
</div>

</div>

**答案：C**

**解析**：  
命题是能判断真假的陈述句。  
A 是祈使句，B 是疑问句，D 含自由变元 `x`，真假随 `x` 变化，均不是命题。  
C 是陈述句，虽然为假，但有确定真值，所以是命题。

**知识点讲解**：  
- 命题必须有唯一确定的真值（真或假）。
- 假命题仍然是命题。
- 开语句（含自由变元）不是命题，需加量词或给定变元值后才成为命题。

**易错点**：误认为“假的语句不是命题”。

**同类例题**：  
“北京是中国的首都”是命题；“`x` 是偶数”不是命题；“∀x(x是偶数)”是命题。

---

## 8. 两个公式的逻辑关系

**对应知识点**：[01-命题逻辑 · 二、关键公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#二关键公式等值演算必备>)、[01-命题逻辑 · 套路2 等值演算证明](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#套路-2等值演算证明-a--b>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`G⇔¬(p→q)`，`H⇔p→(q→¬p)`，则 `G` 与 `H` 的关系是（　）。  
A. `H⇒G`　B. `G⇒H`　C. `G⇔H`　D. 以上都不是
</div>

</div>

**答案：B**

**解析**：  
`G ⇔ ¬(p→q) ⇔ ¬(¬p∨q) ⇔ p∧¬q`。  
`H ⇔ p→(q→¬p) ⇔ ¬p∨(¬q∨¬p) ⇔ ¬p∨¬q`。

若 `G` 真，则 `p=1,q=0`，代入 `H=¬1∨¬0=1`，所以 `G⇒H`。  
但 `H` 真时不一定 `G` 真，例如 `p=0,q=0` 时 `H=1` 而 `G=0`，所以 `H⇒G` 不成立。

**知识点讲解**：  
- `p→q ⇔ ¬p∨q`；
- 蕴涵 `A⇒B` 表示“A 真时 B 必真”，不等价于 `A⇔B`；
- 反例是判断“不成立”的最快方法。

**易错点**：把“可推出”误当成“等值”。

**同类例题**：  
`(p∧q)→r ⇔ ¬p∨¬q∨r ⇔ p→(q→r)`，二者等值。

---

## 9. `∃xP(x)→∀xP(x)` 的类型

**对应知识点**：[01-命题逻辑 · 一、核心概念](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#一核心概念>)、[02-谓词逻辑 · 关键公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#二关键公式>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
设 `G⇔∃xP(x)`，`H⇔∀xP(x)`，则 `G→H` 是（　）。  
A. 可满足式　B. 永真式　C. 永假式　D. 前束范式
</div>

</div>

**答案：A**

**解析**：  
取论域 `{1,2}`：
- 若所有对象都满足 `P`，则前后件均真，公式为真；
- 若恰有一个对象满足 `P`，则前件真、后件假，公式为假；
- 若都不满足 `P`，则前件假，公式为真。

所以该公式既可为真也可为假，是可满足式但不是永真式。

**知识点讲解**：  
- 可满足式：存在至少一组赋值使其为真；
- 永真式：所有赋值都为真；
- 永假式：所有赋值都为假。
- 非空论域下，`∀xP(x)→∃xP(x)` 才是永真式；反过来不一定。

**易错点**：看到“全称”和“存在”就误判为永真。

**同类例题**：  
`∃xP(x)→∃x¬P(x)` 是可满足式：论域中一真一假时为真，全真时为假。

---

## 10. 割点与点割集

**对应知识点**：[11-图论基础 · 5. 割点与桥](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#5-割点与桥>)、[11-图论基础 · 套路4 找割点/桥](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#套路-4找割点桥>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
如右图所示，以下说法正确的是（　）。  
A. `{a,c}` 是点割集　B. `e` 是割点　C. `{b,d}` 是点割集　D. `a` 是割点
</div>

</div>

**答案：B**

**解析**：  
图中 `d` 是悬挂点，只与 `e` 相连。删除 `e` 后，`d` 与其余部分断开，所以 `e` 是割点。  
- 删除 `{a,c}` 后剩 `b,e,d`，仍有 `b-e-d` 连通；
- 删除 `{b,d}` 后剩 `a,c,e`，构成三角形连通；
- 删除 `a` 后，其余部分仍连通。

**知识点讲解**：  
- 割点：删除该顶点及其关联边后，图的连通分支数增加。
- 点割集：删除一组顶点后使图不连通。
- 悬挂点的唯一邻接点通常是割点。

**易错点**：把“删除后顶点数减少”误当成“点割集”；关键是连通分支数是否增加。

**同类例题**：  
树中任意非叶子结点都是割点；星形图的中心是割点，叶子不是。

---

## 11. 零元

**对应知识点**：资料夹暂无对应文件（左/右零元、零元属于教材代数结构章节）；可参考 [00-复习总纲 · 文件索引](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/00-复习总纲与7天计划.md#四文件索引>)。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
设 `*` 是集合 `A` 上的二元运算，下列说法正确的是（　）。  
A. 有左零元则一定有右零元  
B. 左右零元不一定相同  
C. 有左右零元则一定有零元  
D. 有零元则不一定有左右零元
</div>

</div>

**答案：C**

**解析**：  
设 `l` 是左零元，`r` 是右零元，则对任意 `x`：

`l*x=l`，`x*r=r`。

令 `x=r`，由左零元得 `l*r=l`；令 `x=l`，由右零元得 `l*r=r`。  
所以 `l=r`，该元素既是左零元又是右零元，即零元。

A 不一定：可构造只有左零元无右零元的运算。  
B 错：左右零元若同时存在必相同。  
D 错：零元按定义就是同时满足左右零元的元素。

**知识点讲解**：  
- 左零元 `θ_l`：`θ_l*x=θ_l`；
- 右零元 `θ_r`：`x*θ_r=θ_r`；
- 零元：同时满足二者，且若存在则唯一。

**易错点**：左右零元“存在时必相等”，但单独存在左零元不保证右零元存在。

**同类例题**：  
在 `A` 上定义 `x*y=x`（左投影运算），则每个元素都是左零元；若 `|A|>1`，没有右零元。

---

## 12. 公式成真指派

**对应知识点**：[01-命题逻辑 · 二、关键公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#二关键公式等值演算必备>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`G⇔p∧(q→¬p)`，使 `G` 真值为 1 的 `p,q` 取值是（　）。  
A. `(1,0)`　B. `(0,1)`　C. `(0,0)`　D. `(1,1)`
</div>

</div>

**答案：A**

**解析**：  
`q→¬p ⇔ ¬q∨¬p`，所以

`G ⇔ p∧(¬q∨¬p) ⇔ (p∧¬q)∨(p∧¬p) ⇔ p∧¬q`。

因此 `G` 真当且仅当 `p=1,q=0`。

**知识点讲解**：  
常用吸收化简：`p∧(p∨q)⇔p`；`p∧¬p⇔0`。  
含蕴涵的公式先化成 `¬` 与 `∨/∧` 再化简，最不容易出错。

**易错点**：直接代入四个选项也可以，但要先化简再判断更稳。

**同类例题**：  
`p∧(q→p) ⇔ p∧(¬q∨p) ⇔ p`。

---

# 二、判断题（正确画 √，错误画 ×，每小题 2 分，共 18 分）

## 1. `P↔Q` 真值

**对应知识点**：[01-命题逻辑 · 1. 命题与联结词](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#1-命题与联结词>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
当且仅当 `P,Q` 的真值均为 1 时，`P↔Q` 的值为 1。（　）
</div>

</div>

**答案：×**

**解析**：  
双条件 `P↔Q` 为真当且仅当 `P` 与 `Q` **真值相同**，即同为 1 或同为 0。

**知识点讲解**：  
`P↔Q ⇔ (P→Q)∧(Q→P)`，它表达“等价”，不是“同时为真”。

---

## 2. 二部图增广路径长度

**对应知识点**：资料夹暂无对应文件（二部图匹配与增广路径未收录于 17 个复习文件）；可结合 [11-图论基础 · 4. 连通性](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#4-连通性>) 复习图论基础。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
二部图中，增广路径的长度一定为奇数。（　）
</div>

</div>

**答案：√**

**解析**：  
增广路径相对于某个匹配而言，从一个未匹配点出发到另一个未匹配点结束，路径上的边交替为“非匹配边、匹配边、非匹配边、……”。首末都是非匹配边，因此非匹配边比匹配边多 1，总边数为奇数。

**知识点讲解**：  
匹配理论中，增广路径是寻找最大匹配的核心工具；伯奇定理指出：匹配最大当且仅当不存在增广路径。

---

## 3. 一笔画条件

**对应知识点**：[12-欧拉图与哈密顿图 · 2. 判定定理](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/12-欧拉图与哈密顿图.md#2-判定定理必考>)、[12-欧拉图与哈密顿图 · 例2 一笔画问题](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/12-欧拉图与哈密顿图.md#例-2一笔画问题>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
无向图 `G` 能够一笔画出的充要条件是 `G` 的度数为奇数的结点个数为 0 或为 2。（　）
</div>

</div>

**答案：×**

**解析**：  
完整定理还要求图是**连通图**（忽略孤立点后）。例如两个不相交的回路，每个顶点度数都是偶数，奇数度顶点数为 0，但它们不能一笔画完。

**知识点讲解**：  
欧拉通路存在条件：
- 欧拉回路：连通 + 所有顶点度数为偶数；
- 欧拉通路（非回路）：连通 + 恰有 2 个奇数度顶点。

**易错点**：漏掉连通性前提。

---

## 4. 谓词等值式

**对应知识点**：[02-谓词逻辑 · 二、关键公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#二关键公式>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`∃x(A(x)→B) ⇔ ∃xA(x)→B`（`B` 中不含 `x`)。（　）
</div>

</div>

**答案：√**

**解析**：  
`∃x(A(x)→B) ⇔ ∃x(¬A(x)∨B) ⇔ (∃x¬A(x))∨B ⇔ ¬∀xA(x)∨B ⇔ ∀xA(x)→B`。

**知识点讲解**：  
量词转换律：
- `¬∀xA(x) ⇔ ∃x¬A(x)`；
- `¬∃xA(x) ⇔ ∀x¬A(x)`。
当 `B` 不含 `x` 时，可把 `∨B` 提到量词外。

---

## 5. 幂集与空集

**对应知识点**：[04-集合论 · 套路3 幂集与笛卡尔积计数](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/04-集合论.md#套路-3幂集与笛卡尔积计数>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`∅∈P({∅})`。（　）
</div>

</div>

**答案：√**

**解析**：  
`P({∅})={∅,{∅}}`，所以 `∅` 确实是它的一个元素。

**知识点讲解**：  
`P(A)` 是 `A` 的所有子集构成的集合。空集是任何集合的子集，因此 `∅∈P(A)` 恒成立；但 `∅∈A` 不一定成立。

---

## 6. 自由变元与约束变元

**对应知识点**：[02-谓词逻辑 · 例4 自由变元与约束变元](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#例-4自由变元与约束变元>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
在谓词公式中，一个变元只能是自由变元和约束变元中的一种。（　）
</div>

</div>

**答案：×**

**解析**：  
如果说的是“变元的一次出现”，则每次出现确实非自由即约束；但同一个变元**符号**可以在同一公式中既有约束出现又有自由出现，例如 `∀xP(x)∧Q(x)` 中的 `x`。

**知识点讲解**：  
判断自由/约束要看具体**出现位置**，不能只看变元名字。

---

## 7. 可达矩阵

**对应知识点**：[11-图论基础 · 6. 图的表示](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#6-图的表示>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
图 `G` 的可达矩阵 `P(G)` 是刻画 `G` 中任意两个结点的可达关系。（　）
</div>

</div>

**答案：√**

**解析**：  
可达矩阵 `P` 中 `p_ij=1` 表示从 `v_i` 可达 `v_j`，`p_ij=0` 表示不可达。它是邻接矩阵的传递闭包。

**知识点讲解**：  
对有向图，可达关系具有自反性和传递性，因此可达矩阵对角线全为 1（通常规定顶点到自身可达）。

---

## 8. 等价关系与划分

**对应知识点**：[05-二元关系 · 4. 基本定理](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-基本定理>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
集合 `A` 上的任何一个等价关系都对应集合 `A` 的一个划分。（　）
</div>

</div>

**答案：√**

**解析**：  
等价关系的所有等价类两两不交且并为 `A`，构成 `A` 的一个划分；反之，任一划分确定一个等价关系：同块即相关。

**知识点讲解**：  
这是等价关系基本定理，也是求等价类、商集的理论依据。

---

## 9. 闭包交换

**对应知识点**：[05-二元关系 · 4. 关系的闭包](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-关系的闭包>)、[05-二元关系 · 六、易错点](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#六易错点>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`ts(R)=st(R)`。（　）
</div>

</div>

**答案：×**

**解析**：  
取 `A={1,2}`，`R={(1,2)}`：
- `s(R)={(1,2),(2,1)}`，再取传递闭包：`ts(R)={(1,2),(2,1),(1,1),(2,2)}`；
- `t(R)={(1,2)}`，再取对称闭包：`st(R)={(1,2),(2,1)}`。

二者不等。

**知识点讲解**：  
闭包算子一般不可交换。等价闭包需要 `tsr(R)` 或 `str(R)` 并补自反；单独 `ts` 与 `st` 不保证相等。

---

# 三、填空题（每小题 2 分，共 12 分）

## 1. 树的边数

**对应知识点**：[13-树 · 4. 树的性质](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/13-树.md#4-树的性质>)、[13-树 · 2. 树的等价刻画](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/13-树.md#2-树的等价刻画必考>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
一棵无向树 `T` 中有 3 个 3 度结点、1 个 2 度结点，其余均为 1 度结点，则 `T` 共有 ______ 条边。
</div>

</div>

**答案：8**

**解析**：  
设 1 度结点有 `x` 个，则结点数 `n=3+1+x=4+x`。  
度数之和 `=3×3+1×2+x=11+x`。  
树的度数之和 `=2(n−1)=2(3+x)=6+2x`。  
所以 `11+x=6+2x`，得 `x=5`，从而 `n=9`，边数 `=n−1=8`。

**知识点讲解**：  
树的常用性质：`m=n−1`，`Σdeg(v)=2m=2(n−1)`。

**同类例题**：  
树中有 2 个 3 度点、4 个 2 度点，其余为叶子。设叶子 `x`，则 `2×3+4×2+x=2(2+4+x−1)`，解得 `x=8`，边数 `13`。

---

## 2. 前束范式

**对应知识点**：[02-谓词逻辑 · 二、关键公式](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#二关键公式>)、[02-谓词逻辑 · 4. 双重辖域](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#4-双重辖域>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`∃xF(y,x)→∀yG(y)` 的前束范式为 ______。
</div>

</div>

**答案**：`∀x∀z(¬F(y,x)∨G(z))`，其中 `y` 为自由变元，`z` 是改名后的新变元。

**解析**：  
```text
∃xF(y,x)→∀yG(y)
⇔ ¬∃xF(y,x) ∨ ∀yG(y)
⇔ ∀x¬F(y,x) ∨ ∀yG(y)
```
为避免把后件的约束 `y` 与前件中自由的 `y` 混淆，先把后件改名为 `∀zG(z)`：

```text
⇔ ∀x¬F(y,x) ∨ ∀zG(z)
⇔ ∀x∀z(¬F(y,x)∨G(z))
```

**知识点讲解**：  
化前束范式三件事：消去 `→/↔`、把 `¬` 内移、把量词提到最前面。提取量词前必须先做**变元改名**，避免捕获自由变元。

**易错点**：写成 `∀x∀y(¬F(y,x)∨G(y))` 是错误的，因为它把原来自由的 `y` 错误地约束住了。

**同类例题**：  
`∃xP(x)→∃yQ(y)` 的前束范式为 `∀x∃y(¬P(x)∨Q(y))`。

---

## 3. 邻接矩阵与长度为 2 的路

**对应知识点**：[11-图论基础 · 6. 图的表示](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#6-图的表示>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
设 `D=<V,E>`，`V={v1,v2,v3,v4,v5}`，邻接矩阵
</div>

</div>

```text
1 1 0 0
1 0 1 0
1 0 1 1
0 0 1 1
```

则 `deg⁻(v2)=______`，图 `D` 中长度为 2 的路共有 ______ 条。

**答案：`deg⁻(v2)=1`；长度为 2 的路共 `21` 条。**

**解析**：  
题干写 `V` 有 5 个元素，但矩阵是 4 阶（印刷不一致）。按给出的 4 阶矩阵计算：
- `deg⁻(v2)` 是第 2 列元素之和：`1+0+0+0=1`。
- `A²` 的第 `(i,j)` 个元素是从 `v_i` 到 `v_j` 长度为 2 的路数。计算得

```text
A² =
2 1 1 0
2 1 1 1
2 1 2 2
1 0 2 2
```

全部元素之和 `=21`。

**知识点讲解**：  
有向图邻接矩阵 `A=(a_ij)` 中：
- 第 `i` 行和 = 出度 `deg⁺(v_i)`；
- 第 `j` 列和 = 入度 `deg⁻(v_j)`；
- `(A^k)_ij` = 从 `v_i` 到 `v_j` 长度为 `k` 的路（walk）数。

---

## 4. 幂集差

**对应知识点**：[04-集合论 · 套路3 幂集与笛卡尔积计数](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/04-集合论.md#套路-3幂集与笛卡尔积计数>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`A={a,b}`，`B={b}`，则 `P(A)−P(B)=______`。
</div>

</div>

**答案**：`{{a},{a,b}}`

**解析**：  
`P(A)={∅,{a},{b},{a,b}}`，`P(B)={∅,{b}}`，作差得 `{{a},{a,b}}`。

**知识点讲解**：  
幂集差按“集合作为元素”做差，不是 `A−B` 后再取幂集。

---

## 5. 有限域上消去量词

**对应知识点**：[02-谓词逻辑 · 1. 个体词、谓词、量词](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#1-个体词谓词量词>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`D={a,b}`，则 `∀x∃yQ(x,y)` 可消去量词为 ______。
</div>

</div>

**答案**：`(Q(a,a)∨Q(a,b))∧(Q(b,a)∨Q(b,b))`

**解析**：  
`∀x` 展开为两个 `x` 取值同时成立；每个 `∃y` 展开为析取。

**知识点讲解**：  
有限论域 `D={d1,...,dn}` 下：
- `∀xP(x) ⇔ P(d1)∧...∧P(dn)`；
- `∃xP(x) ⇔ P(d1)∨...∨P(dn)`。

---

## 6. 整除计数

**对应知识点**：[08-容斥原理与鸽巢原理 · 4. 对立形式（补集）](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/08-容斥原理与鸽巢原理.md#4-对立形式补集>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
1 到 600 中不能同时被 6 和 8 整除的整数个数为 ______。
</div>

</div>

**答案：575**

**解析**：  
“同时被 6 和 8 整除”即被 `lcm(6,8)=24` 整除。  
1~600 中 24 的倍数有 `⌊600/24⌋=25` 个。  
所以不能同时被二者整除的数有 `600−25=575` 个。

**知识点讲解**：  
“同时被 m 和 n 整除”用最小公倍数；“被其中至少一个整除”用容斥：`⌊N/m⌋+⌊N/n⌋−⌊N/lcm(m,n)⌋`。

**易错点**：若题意是“既不能被 6 整除也不能被 8 整除”，答案才是 `600−100−75+25=450`。本题有“同时”二字，按 575 处理。

---

# 四、解答题（每小题 4 分，共 16 分）

## 1. 最小生成树（电话网架设）

**对应知识点**：[13-树 · 1. Kruskal 算法（避圈法）](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/13-树.md#1-kruskal-算法避圈法>)、[13-树 · 2. Prim 算法（加点法）](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/13-树.md#2-prim-算法加点法>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
七个区之间的带权图如下，给出最优架设方案并计算总长度。
</div>

</div>

**答案**：最小生成树总权值 **21**，一组最优边为：

`(v6,v1)[1]，`(v7,v2)[2]，`(v2,v5)[3]，`(v2,v1)[4]，`(v7,v4)[5]，`(v4,v3)[6]`。

**解析**：  
图中边权整理如下：

| 边 | 权 | 边 | 权 | 边 | 权 |
|---|---:|---|---:|---|---:|
| v1-v6 | 1 | v7-v2 | 2 | v7-v5 | 3 |
| v2-v5 | 3 | v7-v1 | 4 | v2-v1 | 4 |
| v6-v7 | 4 | v7-v4 | 5 | v3-v4 | 6 |
| v4-v5 | 6 | v7-v3 | 7 | v3-v6 | 8 |

用 Kruskal 避圈法：
1. 取 `v1-v6`（1）；
2. 取 `v7-v2`（2）；
3. 取 `v2-v5`（3）；
4. 取 `v2-v1`（4），连通两个分量；
5. `v7-v5`（3）会成圈，跳过；`v7-v1`（4）也会成圈，跳过；
6. 取 `v7-v4`（5）；
7. 取 `v3-v4`（6），此时 7 个顶点全部连通。

总权值 `1+2+3+4+5+6=21`。  
用 `(v7,v1)[4]` 代替 `(v2,v1)[4]` 也得到另一棵最小生成树，总权值仍为 21。

**知识点讲解**：  
- 生成树：含全部顶点、无回路、边数 `n−1`；
- 最小生成树：总权值最小的生成树；
- Kruskal 算法：按权值从小到大选边，只要不成圈就加入；
- Prim 算法：从一个顶点出发，每次加入连接已选集合与外部的最小边。

**易错点**：只选“局部最小边”而不检查是否成圈。

---

## 2. 偏序集与哈斯图

**对应知识点**：[05-二元关系 · 3. 哈斯图画法](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#3-哈斯图hasse-diagram画法>)、[05-二元关系 · 4. 特殊元素](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-特殊元素>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`(A,≤)` 中 `A={1,2,3,4,5,6,8,9,10,12}`，`≤` 为整除关系。  
(1) 作哈斯图；(2) 求 `A` 的最大元、最小元、极大元、极小元；(3) 求 `S={2,4}` 的上界、下界、上确界、下确界。
</div>

</div>

**答案**：

**(1) 哈斯图的覆盖关系**（`a≺b` 表示 `a|b` 且中间无元素）：

```text
1≺2, 1≺3, 1≺5
2≺4, 2≺6, 2≺10
3≺6, 3≺9
4≺8, 4≺12
5≺10
6≺12
```

可分层理解为：

```text
        8        9       10       12
        |        |      /  \     /  \
        4        6     ...      ...
       / \      / \
      2   ...  3   ...
       \      /
         1 -------- 5
```

准确作图时以上面的覆盖边清单为准，只画覆盖边，不画可由传递推出的边。

**(2)**
- 最小元：`1`；
- 最大元：不存在（没有元素是 `A` 中所有元素的倍数）；
- 极大元：`{8,9,10,12}`；
- 极小元：`{1}`。

**(3)** 对 `S={2,4}`：
- 上界：`{4,8,12}`；
- 下界：`{1,2}`；
- 上确界：`4`；
- 下确界：`2`。

**解析**：  
上界需同时被 `2` 和 `4` 整除，即 4 的倍数；下界需同时整除 `2` 和 `4`，即 gcd 的约数。上确界是上界中的最小元，下确界是下界中的最大元。

**知识点讲解**：  
- 哈斯图只画覆盖关系，自环和传递可得的边省略；
- 最大元/最小元若存在必唯一；极大元/极小元可不唯一；
- 上确界 = 最小上界，下确界 = 最大下界。

**同类例题**：  
在 `({1,2,3,4,6,12},整除)` 中，`S={2,3}` 的上界为 `{6,12}`，下界为 `{1}`，上确界 `6`，下确界 `1`。

---

## 3. 主析取范式与主合取范式

**对应知识点**：[01-命题逻辑 · 2. 主析取范式（DNF）](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#2-主析取范式dnf>)、[01-命题逻辑 · 3. 主合取范式（CNF）](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/01-命题逻辑.md#3-主合取范式cnf>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
用等值演算法求 `(p∨q)→(r∨q)` 的主析取范式、主合取范式，并写出成假指派。
</div>

</div>

**答案**：

```text
主析取范式 = Σm(0,1,2,3,5,6,7)
主合取范式 = ΠM(4) = ¬p∨q∨r
成假指派 = (p,q,r) = (1,0,0)
```

**解析**：  
先化简：

```text
(p∨q)→(r∨q)
⇔ ¬(p∨q)∨(r∨q)
⇔ (¬p∧¬q)∨q∨r
⇔ [(¬p∧¬q)∨q]∨r
⇔ [(¬p∨q)∧(¬q∨q)]∨r
⇔ ¬p∨q∨r
```

只有 `¬p∨q∨r` 为假时原公式为假，即 `p=1,q=0,r=0`。  
按变量顺序 `p,q,r`，赋值 `100` 对应极大项下标 4，所以主合取范式为 `M4=¬p∨q∨r`。其余 7 个赋值为真，对应主析取范式 `Σm(0,1,2,3,5,6,7)`。

**知识点讲解**：  
- 主析取范式（DNF）：由成真指派对应的极小项析取而成；
- 主合取范式（CNF）：由成假指派对应的极大项合取而成；
- 两者下标集互补。

**易错点**：极小项/极大项的二进制下标顺序要统一，通常把最左变量当最高位。

---

## 4. 关系闭包 `r(R), s(R), t(R)`

**对应知识点**：[05-二元关系 · 4. 关系的闭包](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-关系的闭包>)、[05-二元关系 · Warshall 算法说明](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/05-二元关系.md#4-关系的闭包>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
`A={a,b,c,d}`，`R={(a,b),(b,a),(b,c),(c,d)}`，计算 `r(R),s(R),t(R)`，其中 `t(R)` 要求用矩阵求解。
</div>

</div>

**答案**：

```text
r(R) = R ∪ I_A
     = {(a,b),(b,a),(b,c),(c,d),
        (a,a),(b,b),(c,c),(d,d)}

s(R) = R ∪ R⁻¹
     = {(a,b),(b,a),(b,c),(c,b),(c,d),(d,c)}

t(R) = {(a,a),(b,b),(a,b),(b,a),(b,c),
        (c,d),(a,c),(b,d),(a,d)}
```

传递闭包矩阵（按 `a,b,c,d` 排序）：

```text
     a  b  c  d
a    1  1  1  1
b    1  1  1  1
c    0  0  0  1
d    0  0  0  0
```

**解析**：  
- 自反闭包：补所有自环；
- 对称闭包：补每条边的反向边；
- 传递闭包：凡有路径可达就补捷径。  
从 `a→b→a` 得 `(a,a)`；从 `a→b→c` 得 `(a,c)`；从 `b→a→b` 得 `(b,b)`；从 `b→c→d` 得 `(b,d)`；从 `a→b→c→d` 得 `(a,d)`。

用 Warshall 算法对关系矩阵逐步做布尔矩阵闭包，得到上面的传递闭包矩阵。

**知识点讲解**：  
- `r(R)=R∪I_A`；
- `s(R)=R∪R⁻¹`；
- `t(R)=R∪R²∪R³∪...`，有限集上可用 Warshall 算法；
- 注意闭包算子一般不可交换，如判断题第 9 题。

---

# 五、应用题（每小题 6 分，共 12 分）

## 1. 中国邮递员问题

**对应知识点**：[12-欧拉图与哈密顿图 · 3. 求欧拉回路的算法](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/12-欧拉图与哈密顿图.md#3-求欧拉回路的算法>)、[11-图论基础 · 5. 割点与桥](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/11-图论基础.md#5-割点与桥>)。资料夹未单列“中国邮递员问题”，核心依赖欧拉回路与奇度点配对。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
邮递员从邮局 `a` 出发并回到 `a`，要求经过每条街至少一次，设计最短投递线路。图中边权为：
</div>

</div>

```text
ab=2, af=3, bf=1, be=2, fe=4,
bc=5, ec=2, cd=6, ed=5
```

**答案**：最短总路程 **35**。一组最优线路为：

```text
a → b → c → d → e → c → e → b → e → f → b → f → a
```

其中重复走的边为 `e-c`、`b-e`、`b-f`。

**解析**：  
各顶点度数：
- `deg(a)=2`，`deg(b)=4`，`deg(c)=3`，`deg(d)=2`，`deg(e)=4`，`deg(f)=3`。

奇度顶点为 `c` 和 `f`。  
原图总权值：`2+3+1+2+4+5+2+6+5=30`。  
要使所有顶点度数为偶数，需在 `c` 与 `f` 之间重复一条最短路。最短路为：

`c→e→b→f`，长度 `2+2+1=5`。

所以最短总长 `30+5=35`。在加重复边后的欧拉图上找一条从 `a` 出发的欧拉回路，即得上述线路。

**知识点讲解**：  
中国邮递员问题（Route Inspection）：
1. 若所有顶点度为偶数，最短路线就是欧拉回路；
2. 若有 `2k` 个奇度顶点，需把它们两两配对，重复每对之间的最短路，使重复总权值最小；
3. 再在扩充后的图上求欧拉回路。

**易错点**：只算原图总权值，忘记补充重复边；或配对的路径不是最短路。

---

## 2. 哈夫曼编码

**对应知识点**：[16-离散概率 · 2. 期望与方差](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/16-离散概率.md#2-期望与方差必考>)。资料夹未单列哈夫曼算法；平均码长计算本质是数学期望。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
8 个字母及频率为
</div>

</div>

```text
a:0.07, b:0.19, c:0.02, d:0.06,
e:0.32, f:0.03, g:0.21, h:0.10
```

设计二元前缀码，并求传输 100 个按上述频率出现的符号所需二进制位数。

**答案**：一组哈夫曼编码为：

| 字母 | 频率 | 编码 | 码长 |
|---|---:|---|---:|
| a | 0.07 | 1010 | 4 |
| b | 0.19 | 00 | 2 |
| c | 0.02 | 10000 | 5 |
| d | 0.06 | 1001 | 4 |
| e | 0.32 | 11 | 2 |
| f | 0.03 | 10001 | 5 |
| g | 0.21 | 01 | 2 |
| h | 0.10 | 1011 | 4 |

平均码长：

```text
0.07×4 + 0.19×2 + 0.02×5 + 0.06×4
+ 0.32×2 + 0.03×5 + 0.21×2 + 0.10×4
= 2.61
```

传输 100 个符号需 `100×2.61=261` 个二进制位。

**解析**：  
哈夫曼合并过程（每次取最小两项）：
```text
c(0.02)+f(0.03)=0.05
0.05+d(0.06)=0.11
a(0.07)+h(0.10)=0.17
0.11+0.17=0.28
b(0.19)+g(0.21)=0.40
0.28+e(0.32)=0.60
0.40+0.60=1.00
```
按左 0 右 1 分配即可得到上表编码。编码不唯一，但各字母码长唯一确定，平均码长也唯一。

**知识点讲解**：  
- 前缀码：任一码字都不是另一码字的前缀，可无歧义解码；
- 哈夫曼算法：自底向上每次合并频率最小的两棵树；
- 平均码长 = `Σ p_i × l_i`，即信源熵意义下的期望码长。

**易错点**：不同教材左右分支赋 0/1 的规则不同，编码会不同；只要码长集合正确、前缀无歧义即可。

---

# 六、证明题（每小题 6 分，共 18 分）

## 1. 符号化并构造证明

**对应知识点**：[02-谓词逻辑 · 四、谓词逻辑推理](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/02-谓词逻辑.md#四谓词逻辑推理>)、[03-证明方法 · 1. 直接证明法](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/03-证明方法.md#1-直接证明法>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
符号化下列推理，并使用构造法证明：“三角函数都是周期函数，有些三角函数是连续函数，所以有些周期函数是连续函数”。
</div>

</div>

**符号化**：  
设论域为函数：
- `T(x)`：`x` 是三角函数；
- `P(x)`：`x` 是周期函数；
- `C(x)`：`x` 是连续函数。

前提：
1. `∀x(T(x)→P(x))`；
2. `∃x(T(x)∧C(x))`。

结论：`∃x(P(x)∧C(x))`。

**构造法证明**：  
由前提 2，取一个具体的函数 `c`，使得 `T(c)∧C(c)` 成立。  
由 `T(c)` 和前提 1 的全称实例化，得 `T(c)→P(c)`，从而 `P(c)` 成立。  
于是 `P(c)∧C(c)` 成立。  
由存在引入规则，得 `∃x(P(x)∧C(x))`。证毕。

**知识点讲解**：  
- 构造法证明存在命题：从 `∃x` 前提取出一个“见证”元素，构造出满足结论的对象；
- 全称实例化：`∀xA(x)` 可对任意个体 `c` 推出 `A(c)`；
- 存在引入：`A(c)` 成立可推出 `∃xA(x)`。

**同类例题**：  
由 `∀x(A(x)→B(x))` 与 `∃x(A(x)∧C(x))` 可构造证明 `∃x(B(x)∧C(x))`。

---

## 2. 连续若干天正好 21 盘棋

**对应知识点**：[08-容斥原理与鸽巢原理 · 4. 应用套路](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/08-容斥原理与鸽巢原理.md#4-应用套路>)、[08-容斥原理与鸽巢原理 · 例5 整数问题](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/08-容斥原理与鸽巢原理.md#例-5鸽巢原理整数问题>)

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
一位象棋大师用 3 周准备比赛，每天至少下一盘棋，每周最多 12 盘棋。证明：一定有连续的若干天正好下了 21 盘棋。
</div>

</div>

**证明**：  
设第 `i` 天结束时累计下棋数为 `s_i`，并令 `s_0=0`。每天至少一盘，故

`0=s_0<s_1<s_2<...<s_21`。

每周最多 12 盘，三周共最多 36 盘，故 `s_21≤36`，从而所有 `s_i≤36`。

**情形 1**：若某个 `s_i=21`，则前 `i` 天正好下了 21 盘，结论成立。

**情形 2**：若没有任何 `s_i=21`，则每个 `s_i` 要么小于 21，要么大于 21。构造两个数集：

```text
L = { s_i | s_i < 21 } ⊆ {1,2,...,20}
U = { s_i − 21 | s_i > 21 } ⊆ {1,2,...,15} ⊆ {1,2,...,20}
```

`L` 与 `U` 中一共有 21 个数（每个 `i=1..21` 贡献一个数），但它们都落在只有 20 个元素的集合 `{1,...,20}` 中。由鸽巢原理，`L∩U≠∅`，即存在 `a<b` 使

`s_a = s_b − 21`，也就是 `s_b−s_a=21`。

这表示从第 `a+1` 天到第 `b` 天连续若干天正好下了 21 盘棋。证毕。

**知识点讲解**：  
这是“前缀和 + 鸽巢原理”的经典模型：
- 用累计量把“连续区间和”转化为“两个前缀值之差”；
- 构造两组数，利用范围压缩制造鸽巢；
- weekly ≤12 只用于得到 `s_21≤36`，保证第二组数不超过 20。

**同类例题**：  
13 个人中至少有两个人生日在同一个月：12 个月是 12 个鸽巢，13 个人是 13 只鸽子。

---

## 3. 证明 `<Z,∘>` 是群

**对应知识点**：资料夹暂无对应文件（群的定义与证明属于教材代数结构章节）；可参考 [00-复习总纲 · 文件索引](<file:///E:/study/Xerox.Tyrant/离散数学/期末复习/00-复习总纲与7天计划.md#四文件索引>)。

<div style="border:1px solid rgba(148,163,184,0.45);border-radius:10px;padding:12px 16px;margin:10px 0;display:flex;gap:12px;align-items:flex-start">
<span style="flex:none;width:30px;height:30px;border-radius:50%;background:rgba(59,130,246,0.18);color:#3b82f6;display:inline-flex;align-items:center;justify-content:center;font-weight:bold;font-size:14px">题</span>
<div style="flex:1;line-height:1.6">
在整数集 `Z` 上定义 `a∘b=a+b−4`，证明 `<Z,∘>` 是一个群。
</div>

</div>

**证明**：

**封闭性**：对任意 `a,b∈Z`，`a+b−4∈Z`，故封闭。

**结合律**：
```text
(a∘b)∘c = (a+b−4)+c−4 = a+b+c−8
a∘(b∘c) = a+(b+c−4)−4 = a+b+c−8
```
两者相等，故可结合。

**单位元**：取 `e=4`，则
```text
a∘4 = a+4−4 = a
4∘a = 4+a−4 = a
```
故 `4` 是单位元。

**逆元**：对任意 `a∈Z`，取 `a⁻¹=8−a`，则
```text
a∘(8−a) = a+(8−a)−4 = 4
(8−a)∘a = (8−a)+a−4 = 4
```
故每个元素都有逆元。

综上，`<Z,∘>` 满足封闭性、结合律、有单位元、每个元素有逆元，因此是群。它还是交换群。

**知识点讲解**：  
验证一个代数结构是群，必须逐项检查四条：封闭性、结合律、单位元、逆元。  
本题运算是“平移后的加法”，可用同构观点理解：令 `φ(a)=a−4`，则

`φ(a∘b)=a+b−8=φ(a)+φ(b)`，所以它同构于 `(Z,+)`。

**同类例题**：  
在 `Z` 上定义 `a*b=a+b−3`，则单位是 `3`，`a` 的逆元是 `6−a`，同样构成群。

---

# 考后速记清单

1. 量词看括号；自由变元看出现位置。
2. 关系性质：自反看自环，对称看成对边，反对称禁异点双向，传递查所有路径。
3. 等价关系 = 自反+对称+传递 ↔ 划分。
4. 邻接矩阵：行出列入；`A²` 元素是长度 2 的路数。
5. 强连通看“任意两点互达”，不是底图连通。
6. 树：`m=n−1`，`Σdeg=2m`。
7. 欧拉图：连通 + 奇度点 0 或 2。
8. 中国邮递员：奇度点配对 + 重复最短路 + 欧拉回路。
9. 主析取看真指派，主合取看假指派，下标互补。
10. 闭包不可随意交换：`ts(R)` 不一定等于 `st(R)`。
11. 哈夫曼：每次合并最小两项，平均码长 `Σp_i l_i`。
12. 鸽巢原理：物体数 > 巢数 ⇒ 必有碰撞；前缀和常用来构造“巢”。
13. 群证明四件事：封闭、结合、单位元、逆元，缺一不可。
