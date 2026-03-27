This page describes implementation details relevant to developers who want to understand or modify BubbleFinder's internals.

---

## Theoretical background

BubbleFinder's algorithms are based on the following papers.

The core framework comes from [Sena, Politov et al., 2025](https://arxiv.org/abs/2511.21919), which introduces an SPQR-tree approach to find all snarls and superbubbles in linear time.

For ultrabubbles, we rely on a forthcoming preprint (*Scalable computation of ultrabubbles in pangenomes by orienting bidirected graphs*). It describes how to orient a bidirected graph using DFS, how to resolve conflicts with auxiliary tips, and how to map weak superbubbles back to ultrabubbles.

The weak superbubble detection step uses the linear-time algorithm from [Gärtner & Stadler, 2019](https://www.mdpi.com/1999-4893/12/4/81). BubbleFinder runs this on the oriented skeleton to obtain ultrabubbles.

Finally, the GBZ input format is defined in [Sirén & Paten, 2022](https://academic.oup.com/bioinformatics/article/38/22/5012/6731924). BubbleFinder supports both GBZ and GFA as input formats.

---

## GFA format and bidirected graphs

If you look at `example/tiny1.png`, you will notice that the bidirected edge `{a+, b+}` from the graph image is encoded as:
```text
L	a	+	b	-	0M
```

This is because GFA links are directed. The rule is: for every link
```text
a x b y
```

in the GFA file (where `x, y ∈ {+, -}`), we **flip the second sign** `y` into `¬y`, and build a bidirected edge `{a x, b ¬y}`. Snarls are then found in this bidirected graph.

---

## Orientation projection

Superbubbles are defined on **directed** graphs, but GFA graphs are **bidirected**. In `superbubbles` mode (bidirected, the default), BubbleFinder first converts the bidirected graph into a **doubled directed graph**: each segment `v` gets two oriented copies `v+` and `v-`, and superbubbles are detected between oriented endpoints (e.g. `(a+, e-)` and its mirror `(e+, a-)`).

To report results at the segment level, without depending on the orientation chosen in the doubled graph, we apply an **orientation projection**. In practice, this means two things: mirror pairs like `(a+, e-)` and `(e+, a-)` count as the same bubble, and we then drop the `+/-` signs and sort the two segment names.

The final output is a single unordered pair of segment IDs, e.g. `a e`. The figure below illustrates this process.

<p align="center">
  <img src="example/projection-example.svg" alt="Orientation projection example">
</p>

In this example, the directed graph on segments has three superbubbles with endpoints `(a, b)`, `(b, e)` and `(e, f)`. After running the superbubble algorithm on the doubled graph and applying the orientation projection, BubbleFinder reports exactly these three pairs.