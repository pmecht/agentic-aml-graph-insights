# agentic-aml-graph-insights

## Experiment artefacts

This temporary repository contains selected outputs from my Agentic AI experiment.
For an overview of the experiment, see the accompanying LinkedIn post.
https://lnkd.in/p/eg-2Vvgj

| Artefact | Description |
|---|---|
| `app.log` | Application execution log and activity trace |
| Screenshots | Visual results and graph analysis insights |
| HTML output | Interactive or generated analytical visualisation |
| Video demonstration | Screen recording showing the experiment and its results |

The published materials provide an overview of the experiment, its analytical outputs and the capabilities of locally running Agentic AI coding.



## Instruction

# Task: Implement Scalable Graph-Based Anomaly Detection

Develop and implement an efficient graph-based anomaly detection algorithm to identify potentially suspicious financial transaction patterns associated with money laundering, focusing on layering and integration.

Use exclusively the methodology described in the supplied research text. Prioritize computational efficiency, memory usage, and scalability when processing large graphs.

## 1. Input Datasets

The datasets are located in:

`C:\tmp\RB-dataset\`

Input files:

- `C:\tmp\RB-dataset\GT.gpickle`
- `C:\tmp\RB-dataset\GN.gpickle`

Load and inspect both datasets before processing. Determine their graph structures, node and edge counts, directionality, and available attributes. Do not assume both datasets have identical structures.

Preserve the original datasets.

## 2. Graph Representation

Represent each transaction network as a directed, weighted graph:

- Nodes represent bank accounts.
- Directed edges represent transfers between accounts.
- Edge attributes include transaction count, transferred amount, start year, and end year, where available.

Use the actual attributes found in the datasets.

## 3. Anomaly Detection Pipeline

Implement the following processing stages in order:

**Step 1 – Community Detection**
- Apply the Louvain algorithm.
- Partition the graph into communities.
- Exclude communities containing fewer than three nodes.

**Step 2 – Temporal Filtering**
- Create subgraphs containing edges with a transaction period below one year.

**Step 3 – Amount Filtering**
- Retain edges with an average transaction amount below $10,000.

**Step 4 – Directed Cycle Detection**
- Detect directed simple cycles within the filtered communities.
- Identify potential circular money movements.
- Avoid unnecessary cycle enumeration.

**Step 5 – Subgraph Selection**
- Retain only subgraphs containing at least one directed cycle.

**Step 6 – Directed Path Analysis**
- Calculate directed shortest paths within the retained subgraphs.
- Identify paths with lengths between four and seven edges, inclusive.
- Identify accounts participating in these paths.

**Step 7 – R-Value Calculation**

Calculate:

\[
R = \frac{|P \cap C|}{|P|}
\]

Where:

- \(P\) = nodes participating in qualifying directed paths.
- \(C\) = nodes participating in directed cycles.
- \(P \cap C\) = nodes participating in both.

Use the R-value to measure the overlap between directed paths and cycles.

## 4. Computational Efficiency

The primary constraint is the size of the datasets.

Optimize the implementation to:

- Reduce the graph search space before expensive operations.
- Avoid unnecessary graph copies and repeated calculations.
- Minimize memory consumption.
- Process communities independently where possible.
- Avoid exhaustive cycle detection across the original graph.
- Restrict shortest-path calculations to relevant subgraphs.
- Avoid unnecessary all-pairs shortest-path calculations.
- Reuse intermediate results where possible.

For each processing stage, record:
- Number of nodes.
- Number of edges.
- Processing time.
- Memory considerations.

Identify computational bottlenecks and explain how they are addressed.

Do not assume that exhaustive graph operations are computationally feasible.

## 5. Implementation Requirements

- Implement the complete pipeline in Python.
- Use the existing graph data structures wherever possible.
- Process `GT.gpickle` and `GN.gpickle` separately.
- Handle missing attributes explicitly.
- Ensure that filtering follows the methodology described in the source.
- Make the implementation reproducible.
- Include clear, modular code and concise comments.
- Do not introduce alternative anomaly detection algorithms or methodologies.

## 6. Results

Generate separate results for both datasets, including:

- Original graph statistics.
- Number and size of detected communities.
- Number of edges remaining after each filtering stage.
- Number of subgraphs containing directed cycles.
- Detected directed cycles.
- Qualifying directed paths of length four to seven.
- Accounts participating in both paths and cycles.
- R-values for analyzed subgraphs.
- Processing time and memory considerations.

Identify potentially suspicious accounts and transaction structures for further investigation.

## 7. Final Deliverables

**1. Animated Graph Visualization**
- Create an animated visualization of the transaction network.
- Display detected communities using distinct colors.
- Visualize account nodes and directed transaction edges.
- Illustrate how transactions connect accounts within and between communities.
- Highlight detected directed cycles and suspicious paths.
- Make the animation suitable for exploring large graphs without displaying all nodes and edges simultaneously when this would affect performance.

**2. Analysis of Findings**
- Analyze the detected community structures.
- Identify potentially suspicious transaction patterns.
- Explain the detected cycles and directed paths.
- Analyze the R-values and the overlap between paths and cycles.
- Identify accounts and communities requiring further investigation.
- Compare findings from GT.gpickle and GN.gpickle.
- Discuss relevant patterns, differences, and limitations.
- Support conclusions with quantitative results from the analysis.

**3. Performance Report**
- Report processing time and memory usage.
- Show graph size reductions at each processing stage.
- Identify computational bottlenecks and optimization opportunities.
