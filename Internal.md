# Internals

This page describes implementation details relevant to developers who want to understand or modify BubbleFinder's internals.

---

## Theoretical background

BubbleFinder's algorithms and input formats are grounded in the following papers:

- **Snarls & superbubbles** - [Sena, Politov et al., 2025](https://arxiv.org/abs/2511.21919): introduces the unified SPQR-tree framework used to enumerate all snarls and superbubbles in linear time.

- **Ultrabubbles** - *Scalable computation of ultrabubbles in pangenomes by orienting bidirected graphs* (preprint forthcoming): describes the DFS-based orientation procedure, the conflict resolution via auxiliary tips and the mapping of weak superbubbles back to ultrabubbles.

- **Weak superbubble detection (CLSD)** - [Gärtner & Stadler, 2019](https://www.mdpi.com/1999-4893/12/4/81): the linear-time directed weak superbubble algorithm that BubbleFinder runs on the oriented skeleton to compute ultrabubbles.

- **GBZ input format** - [Sirén & Paten, 2022](https://academic.oup.com/bioinformatics/article/38/22/5012/6731924): defines the GBZ file format for pangenome graphs, which BubbleFinder supports as an input format alongside GFA.

---

## GFA format and bidirected graphs

If you look at `example/tiny1.png` you'll notice that the bidirected edge `{a+, b+}` appearing in the graph image has been encoded as:

```text
L	a	+	b	-	0M
```

This is because in GFA, links are directed. The rule is: for every link

```text
a x b y
```

in the GFA file (where `x, y ∈ {+, -}`), we **flip the second sign** `y` as `¬y`, and make a bidirected edge `{a x, b ¬y}`. Snarls are then computed in this bidirected graph.

---

## Orientation projection

Superbubbles are classically defined on **directed** graphs, whereas GFA graphs are **bidirected**. In `superbubbles` mode (bidirected, the default), BubbleFinder therefore first converts the bidirected graph into a **doubled directed graph**, where each segment `v` has two oriented copies `v+` and `v-`, and superbubbles are detected between oriented endpoints (e.g. `(a+, e-)` and its mirror `(e+, a-)`).

To report results at the level of segments, independently of the arbitrary orientation chosen in the doubled graph, we apply an **orientation projection**:

- mirror pairs like `(a+, e-)` and `(e+, a-)` are treated as the same bubble;
- we then drop the `+/-` signs and sort the two segment names.

The final output is a single unordered pair of segment IDs, e.g. `a e`. This process is illustrated below.

<p align="center">
  <img src="../example/projection-example.svg" alt="Orientation projection example">
</p>

In this example, the directed graph on segments has three superbubbles with endpoints `(a, b)`, `(b, e)` and `(e, f)`. After running the superbubble algorithm on the doubled graph and applying the orientation projection, BubbleFinder reports exactly these three pairs.