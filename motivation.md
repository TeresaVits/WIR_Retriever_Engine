# WIR Summer 2026 - Lost in Translation: Language Bias in Retrieval and Relevance Judgments on LongEval-Sci

## 1. Motivation

The LongEval-Sci test collection is built from CORE, an inherently multilingual corpus of
open-access scientific publications (~870k documents in snapshot 1). Its official relevance
signals are click-based (DCTR), not human-judged. During Stage 2 of the project, our team
created manual, TREC-style relevance judgments (3-graded: 0 - not relevant / 1 - relevant / 2 - highly
relevant) for 32 self-authored topics.

While judging, we observed a systematic problem: one pooled document was written in
`Spanish` and was — for an assessor able to read Spanish or if the other translated as well — clearly relevant or highly relevant to the
topic if applicable. An assessor without Spanish reading competence or not interested on judging the document would almost certainly have labeled the
same document `not relevant`, simply because they could not verify its content. Since our
class judgments were produced by individual assessors with different language backgrounds,
this is not a hypothetical: `assessor language competence silently biases the qrels.`

This anecdote points to two compounding effects in multilingual academic search:

1. **Retrieval bias:** Standard lexical retrieval (BM25 over English queries) systematically
   under-retrieves relevant non-English documents — a Spanish paper rarely shares surface
   tokens with an English query. Such documents often never even enter the judgment pool.

2. **Evaluation bias:** When non-English documents do reach the pool, monolingual assessors
   tend to under-judge them. A system that correctly retrieves relevant non-English documents
   is then penalized by the evaluation instead of rewarded.

Both effects together mean that multilingual relevant content is neither retrieved nor
credited when it is retrieved. This directly touches the reliability of Cranfield-style
evaluation — a topic of active research, including recent work on formalized information
needs and LLM-based relevance assessment (Keller et al., SIGIR 2026).

## 2. Research Questions

**RQ1 (system side):** To what extent does language-aware retrieval — multilingual dense
re-ranking and translation-based query expansion with rank fusion — improve retrieval
effectiveness over a lexical BM25 baseline on the multilingual LongEval-Sci corpus?

**RQ2 (evaluation side):** How does assessor language competence affect manual relevance
judgments, and does correcting for this bias with an LLM-based assessor change the measured
effectiveness and the relative ranking of retrieval systems?

## 3. Hypotheses

- **H1:** A retrieval pipeline that is language-aware (multilingual bi-/cross-encoder
  re-ranking, or reciprocal rank fusion of BM25 runs over original and translated queries)
  retrieves relevant non-English documents that English-only BM25 misses, improving
  nDCG@10 and recall.

- **H2:** Non-English documents in our judgment pool are systematically under-judged.
  Re-judging them with an LLM assessor that is given the full formalized information need
  (query, description, narrative) and is not limited by language competence shifts labels
  upward. Re-evaluating systems on the corrected qrels changes absolute scores and can change
  the system ranking — in favor of language-aware systems.

## 4. Method

**Data:** 
1) LongEval-Sci 2026, snapshot 1 (`longeval-sci-2026/snapshot-1/train/dctr` with roughly
869,902 documents), indexed with PyTerrier. 

2) Topics and qrels: our 32 class topics with 1,752
manual 3-graded judgments.

**Step 1 — Corpus and pool diagnosis:**. Automatic language
identification (fastText lid.176) over the full corpus and all judged documents.

**Preliminary results:** 

1) 24.0% of the corpus is non-English (top languages: `Spanish 6.1%`,
Indonesian 4.8%, Portuguese 3.7%, French 2.3%, German 1.2%). 

2) Of the 1,311 in-corpus judgments, 124 (9.5%) concern non-English documents. 

3) Their `not relevant` rate is 57.3% vs. 36.7% for
English documents — a 20.6-point gap in exactly the direction our H2 predicts — while 53
non-English documents were nevertheless judged relevant by assessors who could read them.
(Side finding: 432 of 1,697 pooled documents are not part of the `snapshot-1/train` slice and
are excluded from analysis and evaluation.)

**Step 2 — Retrieval systems (RQ1):** We compare, using `pt.Experiment`:
- BM25 — lexical baseline (as in the course tutorials);
- BM25 + RM3 — monolingual query expansion (control: gains not caused by multilinguality);
- BM25 ∪ BM25(translated queries) — queries machine-translated into `Spanish` (the largest
  non-English corpus language at 6.1%, and the language of our motivating observation), runs
  merged with reciprocal rank fusion;
- BM25 ≫ multilingual cross-encoder — top-k re-ranked by a multilingual dense model.

**Step 3 — LLM judge (RQ2):** All non-English documents from our pool (plus an equally sized
English control sample) are re-judged by an LLM assessor which is the role we have performed on relevance assessments. The prompt contains the formalized
information need — query, description, and narrative from our topics file — and the document
text, following the UMBRELA-style setup we learnt; the LLM reads the document in its original language.
The English control sample lets us separate "LLM disagrees with humans in general" from
"LLM disagrees specifically on non-English documents".

**Step 4 — Analysis:** 

(a) Label-shift analysis and inter-assessor agreement (Cohen's κ)
between human and LLM judgments, split by document language. 

(b) `pt.Experiment` on original vs. language-corrected qrels: per-topic deltas, paired significance tests (Wilcoxon / paired
t-test with correction), and Kendall's τ between the two system leaderboards.

## 5. Expected Contribution

A small but controlled case study showing:

1) whether language-aware components pay off on a
real multilingual academic corpus; 

2) whether — and how much — assessor language
competence distorts a class-built (our work done) test collection. Both questions arise from a single,
personally observed judgment situation, and both are answerable with our own topics, our own
qrels, and our own PyTerrier system.

## 6. Contributions (to be completed as-we-go)

`TF-IDF-Gang`

| Team member          | Contribution                                      |
|----------------------|---------------------------------------------------|
| Rafael Barros        | Final-Paper, Notebook 1: corpus-language-analysis |
| Teresa Lacerda       | ...                                               |
| Temiloluwa Sangobiyi | ...                                               |
