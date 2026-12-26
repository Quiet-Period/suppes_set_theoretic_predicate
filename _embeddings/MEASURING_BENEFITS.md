# Predicate artifacts and vector embeddings

> This document was generated using AI to help estimate the value of such a technique as **Vector Embedding Optimization**.

## Finding

For one example, the extracted text of McKinsey, Sugar, and Suppes's
[1953 paper](https://doi.org/10.1512/iumj.1953.2.52012) contains **46,917
characters**; the complete
[`ClassicalMechanicsPredicate.lean`](../_lean/ClassicalMechanicsPredicate.lean)
file contains **2,553**, a **94.56% reduction** in characters. These are
different representations, not equivalent texts: the Lean file captures an
abstract axiom schema, not the paper's full exposition or its embedding
theorems. In particular, its signature leaves mathematical operations and
properties abstract. Compression does not establish semantic fidelity or
retrieval improvement.

This is a one-paper sizing estimate, not a measured embedding benchmark.
No embedding model, tokenizer, retrieval index, or relevance judgments were
used. The embedding-price example is hypothetical; the separate LLM example
uses a published API price.

## Measured inputs

Measured on 2026-12-26 using macOS PDFKit, with the original
[paper PDF](https://suppescorpus.stanford.edu/sites/g/files/sbiybj32751/files/media/file/axiomatic_foundations_of_classical_particle_mechanics_2.pdf)
and the complete Lean file, including comments and proofs:

| Input | Characters | UTF-8 bytes | Whitespace-separated items |
|---|---:|---:|---:|
| Extracted paper text, 20 pages | 46,917 | 47,308 | 8,676 |
| Lean predicate file | 2,553 | 2,659 | 363 |

Character counts are Swift `String.count` (extended grapheme clusters).
Paper pages were joined with one newline; all pages had extractable text.
The PDF contains imperfect extracted text, so counts include extraction
artifacts; OCR or another PDF extractor may yield different results. A
whitespace-separated item is not necessarily a word in mathematical text or
code. Neither characters nor whitespace items are model tokens.

The measured PDF SHA-256 is
`860af06be7ad2871606f9a2f8a4343b57bcaa67de3c69e6293775000b22e5f36`;
the measured Lean file SHA-256 is
`aede6c7adb41d9f1e5b4139db340bb11205f5c3ab510605e033bdba63df41012`.
The source is one of several references in the repository; this comparison
does not cover the other papers or the book.

To reproduce the counts on macOS, download the paper PDF locally, then run
from the repository root, replacing `/path/to/paper.pdf`:

```sh
swift - /path/to/paper.pdf _lean/ClassicalMechanicsPredicate.lean <<'SWIFT'
import Foundation
import PDFKit

guard let document = PDFDocument(url: URL(fileURLWithPath: CommandLine.arguments[1]))
else { fatalError("Cannot open PDF") }
var pages: [String] = []
for index in 0..<document.pageCount {
    guard let text = document.page(at: index)?.string,
          !text.trimmingCharacters(in: .whitespacesAndNewlines).isEmpty
    else { fatalError("Missing text on page \(index + 1)") }
    pages.append(text)
}
func report(_ label: String, _ text: String) {
    print(label, "characters:", text.count, "bytes:", text.utf8.count,
          "whitespace items:", text.split(whereSeparator: { $0.isWhitespace }).count)
}
print("pages:", document.pageCount)
report("paper", pages.joined(separator: "\n"))
report("Lean", try String(contentsOfFile: CommandLine.arguments[2], encoding: .utf8))
SWIFT
```

## Illustrative embedding cost and storage

For a **hypothetical** uniform rate of $0.02 per million input tokens and
an assumption of one token per four measured characters for both inputs,
rounding each input up:

| Replacement scenario, one indexing pass | Paper | Lean artifact |
|---|---:|---:|
| Assumed input tokens | 11,730 | 639 |
| Assumed embedding charge | $0.00023460 | $0.00001278 |

The illustrative difference is **$0.00022182 per paper**, or **$2.2182
for 10,000 independent papers of exactly these sizes**. This 94.55% token
cost reduction follows from the assumed constant character-to-token ratio,
not from a tokenizer measurement. Mathematical notation, OCR artifacts, and
Lean syntax may tokenize very differently; actual savings could differ
substantially. Retokenize the exact text with the selected model, including
chunk overlap, prefixes and other embedded metadata, then calculate
`input_tokens × price_per_million / 1,000,000`.

### Institutional-scale illustration

The Library of Congress [reports](https://www.loc.gov/about/fascinating-facts/)
receiving approximately 15,000 items and adding more than 10,000 items to
its collections **per working day**. Assuming 250 working days, that
illustrates approximately 3.75 million items received and more than 2.5
million added per year; these are mixed-format items, not counts of research
articles or texts embedded. The Library's figures do not establish that it
processes 4–6 million articles annually. For another point of comparison,
the National Library of Medicine [reported](https://www.nlm.nih.gov/bsd/medline_cit_counts_yr_pub.html)
981,270 MEDLINE citations with a 2022 publication date in its January 2023
baseline; publication-year citations are not annual full-text processing
counts.

For a **hypothetical** organization embedding 4–6 million papers per year,
all with the same assumed sizes and prices as above, one replacement
indexing pass would cost:

| Papers per year | Paper embeddings | Predicate embeddings | Gross embedding charge avoided |
|---|---:|---:|---:|
| 4 million | $938.40 | $51.12 | $887.28 |
| 6 million | $1,407.60 | $76.68 | $1,330.92 |

These are illustrative annual gross differences, **not verified savings
for either institution**. They assume every paper is replaced by a
predicate of the measured size, with no change in indexing frequency.
Actual net savings would need to account for predicate generation and
verification costs and the other exclusions below; retaining and embedding
both representations does not yield these replacement savings.

The calculation assumes replacement, a single embedding pass, no minimum
charges, and no truncation. It excludes conversion and verification costs,
query embeddings, re-indexing, storage, retrieval, generation, and any
discounts. If both representations are indexed, embedding the predicate is
an **additional** charge, not a replacement saving. A hybrid system could
still reduce downstream context costs, but that requires measurement.

As a separate vector-storage illustration, suppose each of the 20 paper
pages is one valid model input and the complete Lean file is one valid model
input, and every input produces one 768-dimensional float32 vector. Raw
vector payload is then 20 × 768 × 4 = **61,440 bytes** for paper-only,
versus **3,072 bytes** for predicate-only, a **95% reduction**. Keeping
both takes **64,512 bytes**, or 5% more than paper-only. This is not a
measured index: actual model limits, chunking, overlap, vector dimensions,
quantization, metadata, and index overhead change the result.

## Illustrative LLM processing costs

The same assumed token counts can illustrate the cost of sending context to
an LLM, independently of embedding costs. For example, OpenAI's
[published API pricing](https://developers.openai.com/api/docs/pricing),
checked on 2026-12-26, lists GPT-5.4 standard uncached input at $2.50 per
million tokens for requests of up to 272,000 input tokens. Prices and
conditions may change.

Assuming each call substitutes the whole paper with its predicate:

| Context per call | Assumed input tokens | Context input charge per call |
|---|---:|---:|
| Full paper | 11,730 | $0.0293250 |
| Predicate | 639 | $0.0015975 |
| Difference | 11,091 | $0.0277275 |

At **4 million calls per year**, the illustrative gross difference is
**$110,910**; at **6 million calls**, it is **$166,365**. These are counts
of LLM calls, not distinct papers or verified institutional workloads.
Repeated use of the same predicate could contribute to the call count.

These are gross context-input differences, not measured net savings.
The token counts use the same unverified four-characters-per-token
assumption above. The comparison assumes identical other prompt and output
costs, no caching or discounts, and no need to retrieve the original paper.
It excludes the potentially substantial cost of generating and verifying
predicates, which may require processing the original text. Cached input,
partial-paper retrieval, different output lengths, and additional source
lookups can change the result. A predicate may omit information necessary
for a task, so evaluate answer quality as well as cost.

## Measuring retrieval quality

Use **normalized discounted cumulative gain at rank 10 (nDCG@10)** as the
primary quality metric. It rewards highly relevant results appearing early
and supports graded relevance judgments; see Järvelin and Kekäläinen,
[Cumulated gain-based evaluation of IR techniques](https://doi.org/10.1145/582415.582418)
(2002). Also report Recall@10 and operational measures such as input
tokens, vector count, index bytes, and query latency. The
[BEIR benchmark](https://arxiv.org/abs/2104.08663) illustrates evaluation
across varied retrieval tasks and the value of a lexical baseline.

For each query, assign relevance grades 0 (irrelevant), 1 (partially
relevant), or 2 (highly relevant) to candidate **source papers**. Compute
`DCG@10 = Σ(i=1..10) (2^rel_i - 1) / log2(i + 1)` and divide by the
ideal DCG@10 from the same judged papers. Report the mean across queries;
queries with no judged relevant papers have undefined nDCG and should be
reported separately. Recall@10 is the fraction of all judged relevant
papers retrieved in the top 10, averaged over queries with relevant papers.
Treat grades 1 and 2 as relevant for recall.

Suggested experiment:

1. Assemble multiple original papers and corresponding predicate artifacts,
   with stable source IDs and explicit links between each artifact and its
   source. Include unrelated papers as distractors and retain the original
   sources: predicates need not preserve every claim or result.
2. Independently write and judge a held-out query set covering both axioms
   and material that may be omitted, such as proofs and consequences. Pool
   candidates from all systems for blinded relevance judgments; incomplete
   judgments can bias both metrics. Keep query construction and judgments
   separate from choosing the model, chunking, or prompts.
3. Compare source-only, predicate-only, and source-plus-predicate indexes
   using the same fixed embedding model, query encoder, similarity function,
   and search budget. Set and disclose model-specific chunking and overlap;
   verify no input is silently truncated. Include BM25 as a lexical
   baseline, with the same corpus and judgments.
4. Map retrieved chunks and predicates to their parent source-paper IDs,
   collapse duplicate IDs before taking the top 10, and use the same
   document-level judgments for every system. Specify the chunk candidate
   depth and aggregation/ranking method in advance. Measure retrieval of
   original evidence passages separately if passage-level fidelity matters.
5. Report each system's mean nDCG@10 and Recall@10, plus paired
   query-level differences and bootstrap confidence intervals. Break out
   results for omitted-detail versus axiom queries; measure costs and
   latency with the same workload. Do not infer the result from cosine
   similarity between a paper and its own predicate.

The experiment can determine whether a compact predicate improves a
particular retrieval workload at an acceptable cost. It cannot by itself
prove that a formalization is faithful, that a paper is true, or that a
type-checked abstract signature has a concrete intended interpretation.
