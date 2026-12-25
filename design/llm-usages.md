# Ontogeny: LLM usages

Every place this repo calls a language model. All five are in one file, `src/clj/hyperphor/ontogeny/schema_gen.clj`. Everything else in the repo prepares data, renders it, or serves it.

Read from source at commit `555b79e` plus the pinned libraries `com.hyperphor/ellum 0.1.3` and `com.hyperphor/multitool 0.3.4` (read from the jars in `~/.m2`). Nothing was executed: there is no Java runtime in the environment this was written in.

## Overview

| Usage | Input | Output | Tools | Code | Model |
|---|---|---|---|---|---|
| [1. Kinds (phase 1)](#1-kinds-phase-1) | Domain text, optional extra instructions | Clojure map `{kind-keyword description}` | | [`schema_gen.clj:76-91`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L76-L91) | Provider default (`claude-opus-4-8` or `gpt-4.1`), or the `model` request parameter |
| [2. Schema from kinds (phase 2)](#2-schema-from-kinds-phase-2) | Domain, extra, the kinds map, the jazz example schema (6,372 bytes) | Full Alzabo schema as a Clojure map | | [`schema_gen.clj:95-114`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L95-L114) | Same as 1; `max-tokens` 120000 |
| [3. Icons (phase 3)](#3-icons-phase-3) | Kinds of the generated schema that have no `:icon` (name and doc) | Clojure map `{kind-keyword emoji}` | | [`schema_gen.clj:170-192`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L170-L192) | Same as 1 |
| [4. add-doc](#4-add-doc-not-called-by-the-app) | Domain, a whole schema | Raw text for manual review | | [`schema_gen.clj:127-142`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L127-L142) | Same as 1 |
| [5. improve-doc](#5-improve-doc-not-called-by-the-app) | Domain, a whole schema | Raw text for manual review | | [`schema_gen.clj:144-159`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L144-L159) | Same as 1 |

Usages 1 to 3 run, in that order, inside `sgen` ([`schema_gen.clj:216-229`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L216-L229)), which [`handler.clj:33`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/handler.clj#L33) calls for each `GET /api/ontogeny/generate`. Usages 4 and 5 have no caller anywhere in `src/`; they are REPL helpers. **Usage 3 has a call-shape bug that probably makes every generation fail** (see Gaps and risks).

### Files

Call a model: only `schema_gen.clj`, through `hyperphor.ellum.core/complete`.

Only prepare data or serve it (checked, no model call): `core.clj` (startup), `handler.clj` (starts a background job, polls it, serves files), `doc_gen.clj` (writes the schema, renders HTML through Alzabo and graphviz, builds the zip), `directory.clj` (the `/directory` listing), `paths.clj` (file locations), and the whole `src/cljs` frontend (a form plus polling; it only chooses the provider string).

### How the backend and model are chosen

- The frontend's provider dropdown offers `anthropic` and `openai` ([`frontend/core.cljs:27-31`](https://github.com/hyperphor/ontogeny/blob/main/src/cljs/hyperphor/ontogeny/frontend/core.cljs#L27-L31)). It sends `domain`, `extra` and `provider` ([`frontend/events.cljs:34-36`](https://github.com/hyperphor/ontogeny/blob/main/src/cljs/hyperphor/ontogeny/frontend/events.cljs#L34-L36)).
- [`handler.clj:53-55`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/handler.clj#L53-L55) turns a blank provider into `:anthropic` and a blank `model` into `nil`. The UI never sends `model`; only a hand-built URL can.
- When `model` is nil the key is left out of the request (`cond-> ... model (assoc :model model)`), so ellum uses its provider default: `claude-opus-4-8` for Anthropic (`ellum/providers/anthropic.clj:8`), `gpt-4.1` for OpenAI (`ellum/providers/openai.clj:8`).
- Keys come from the environment: `ANTHROPIC_API_KEY` and `OPENAI_API_KEY`. Neither is read by this repo; ellum throws `ANTHROPIC_API_KEY not set` / `OPENAI_API_KEY not set` when missing.
- No temperature, tools, streaming, timeout or retry is configured anywhere. ellum's `api-post` is a bare `clj-http` POST.

### Shared conventions

- Every call uses the same system prompt (below) and sends the user text as one or more `{:role :user}` messages.
- Prompts with `{{...}}` are expanded by `hyperphor.multitool.core/tx`, a macro that reads the variable of the same name from the surrounding `let`. A nil or false variable throws `Missing template parameter`; an empty string is fine.
- Responses are read as Clojure code. `extract-clojure` ([`schema_gen.clj:38-48`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L38-L48)) takes a fenced block if there is one, otherwise `read-string`s the whole reply. The result is evaluated by the Clojure reader (`read-string`, with `TODO safety` in the source), so the reply is trusted as data.
- On any exception in a call, `dump-failure!` ([`schema_gen.clj:65-71`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L65-L71)) writes the request, the phase, the domain and the exception data (including the raw reply text when parsing failed) to a file under the failure directory from `paths/failure-file`, logs the path, and rethrows.
- Nothing else is logged about prompts or replies, except `sgen` printing the kinds map to stdout with `prn` ([`schema_gen.clj:226`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L226)).

### System prompt (all five usages)

[`schema_gen.clj:19-20`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L19-L20)

> You are a knowledge representation expert who knows how to create clean and elegant ontologies and schemas for various domains

---

## 1. Kinds (phase 1)

**Purpose and trigger.** Ask for every entity type the domain needs, before any field is written, so phase 2 can use reference types instead of `:string`. Started by `sgen`, which `run-job!` ([`handler.clj:29-40`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/handler.clj#L29-L40)) calls in a background `future` after `GET /api/ontogeny/generate`. Call at [`schema_gen.clj:88`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L88).

**Model and settings.** Provider and model as described above. Default `max-tokens` of the provider (4096, set by ellum when the request has none). No other settings.

**The prompt.** One user message, [`schema_gen.clj:78-82`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L78-L82). `extra` is the free-text "Extra instructions" field, empty by default; when empty the sentence ends in a trailing space.

> List all significant entity types (kinds) needed for a ***«domain»*** domain schema. ***«extra»***  
> Include not just the main entities but also supporting types that are often lazily represented as strings — things like anatomical parts, material types, classifications, controlled vocabularies, etc. that benefit from being first-class entities with their own attributes.  
> Return ONLY a Clojure map (no prose) of keyword kind-names to brief description strings.  
> Avoid spaces in keywords.  
> Example: {:Fossil "A preserved specimen" :AnatomicalPart "A body part or skeletal element" :Taxon "A taxonomic unit"}

**Answer format.** Requested in the prompt only; nothing enforces it. A Clojure map, bare or in a code fence.

| Part | Type | Required? | Meaning |
|---|---|---|---|
| Map key | keyword | yes | Kind name, e.g. `:Fossil` |
| Map value | string | yes | Short description of the kind |

**Inputs and outputs.** In: `domain`, `extra`. Out: the parsed map, held in memory and passed to phase 2. It is not stored.

**Guards.** Only that the reply parses as Clojure. There is no check that the result is a map. If it is not a map, `(keys kinds-map)` in phase 2 either throws or silently gives nonsense.

**Fragile.**
- If the reply is a map with unquoted or space-containing keywords, the reader may fail or produce odd keys. The "Avoid spaces in keywords" line was added to reduce this (commit `68f2f42`).
- `extract-clojure` re-throws any failure as `Clojure extract failure` with the raw text in ex-data. That text lands in the failure dump file, not in the user-facing error.

---

## 2. Schema from kinds (phase 2)

**Purpose and trigger.** Produce the full Alzabo schema, given the kinds from phase 1. Second call inside `sgen`. Call at [`schema_gen.clj:111`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L111).

**Model and settings.** As usage 1, plus `:max-tokens 120000` ([`schema_gen.clj:108`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L108)), with a `TODO` saying it may be model-dependent.

**The prompt.** Three user messages in one request ([`schema_gen.clj:98-107`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L98-L107)). `kinds-list` is the kind names without colons, joined with `, `. The second and third messages are built with `str`, not `tx`.

Message 1:

> Create a complete Alzabo schema for the ***«domain»*** domain using exactly these kinds: ***«kinds-list»***.  
> For each kind, define its fields with :type, :cardinality (when :many), :doc, and for string fields :examples with 2-3 representative values.  
> IMPORTANT: whenever a field represents a concept that exists as a kind in the list above, use a reference type (the kind keyword) rather than :string.  
> Avoid spaces in keywords.  
> ***«extra»***

Message 2:

> kinds with descriptions: ***«the kinds map from phase 1, printed with pr-str»***

Message 3:

> example schema format: ***«the full text of resources/jazz-schema-example.edn, 226 lines, read with slurp»***

The example file is a jazz-music schema: top-level `:version`, `:title`, `:kinds` (each with `:doc`, optional `:extends`, and `:fields`), and enums. It is read from the classpath on every call ([`schema_gen.clj:24-27`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L24-L27)).

**Answer format.** Requested only by the example; nothing enforces it. A Clojure map in Alzabo's schema format. No schema or validator is applied here; Alzabo's renderer is the first consumer.

**Inputs and outputs.** In: domain, extra, kinds map, example file. Out: the schema map, passed to `add-icons`, then to `doc-gen/generate`, which writes `<data-dir>/.../<slug>.edn` and renders the HTML.

**Guards.** Parses as Clojure; nothing else. The prompt says "using exactly these kinds"; no code checks that the output has the same kinds.

**Fragile.**
- `max-tokens 120000` is sent to whichever provider is selected. ellum passes it as `max_tokens` (or `max_completion_tokens` for `o*`/`gpt-5*` models) unchanged (`ellum/providers/openai.clj:122-134`). The `gpt-4.1` default almost certainly has a lower output limit than that, so selecting OpenAI in the UI probably fails with an API error. I did not call it to confirm.
- The call is non-streaming with no timeout or retry set here; the handler's comment says a generation takes 2-5 minutes.
- Failure costs the same as success (see `design/cost.md`).

---

## 3. Icons (phase 3)

**Purpose and trigger.** Propose one emoji `:icon` for kinds where an obvious one exists, skipping the rest. Called by `add-icons` ([`schema_gen.clj:209-214`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L209-L214)), which `sgen` calls as its last step ([`schema_gen.clj:229`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L229)). Call at [`schema_gen.clj:186`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L186).

**Model and settings.** As usage 1. No `max-tokens` is set, so the provider default (4096) applies.

**The prompt.** Two user messages ([`schema_gen.clj:176-182`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L176-L182)). `candidates` is a map of each kind that has no `:icon` to its `:doc`. If there are no candidates, no call is made.

Message 1:

> Given this list of entity kinds (kind name to short description) for a ***«domain»*** domain Alzabo schema, propose a single emoji as an :icon for ONLY the kinds where an obvious, widely-recognized emoji exists.  
> Be conservative — it's expected and fine to skip most kinds. Skip any kind where no emoji fits well, where the fit is a stretch, or where it would just be decorative noise.  
> Return ONLY a Clojure map from kind keyword to a single emoji character string, e.g. {:person "🧑" :venue "📍"}. Omit every kind you're skipping — do not include them with nil or empty values.

Message 2:

> kinds: ***«the candidates map, printed with pr-str»***

**Answer format.** Requested in the prompt only.

| Part | Type | Required? | Meaning |
|---|---|---|---|
| Map key | keyword | yes | A kind from the schema |
| Map value | string | yes | One emoji; skipped kinds are left out |

**Inputs and outputs.** In: the schema from phase 2. Out: the same schema with `:icon` added on some kinds (`merge-icons`, [`schema_gen.clj:194-207`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L194-L207)).

**Guards.**
- `propose-icons` throws if the reply is not a map ([`schema_gen.clj:187-189`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L187-L189)).
- `merge-icons` is pure code and is the strongest guard in the repo. It skips a kind that is not in the schema, already has an `:icon`, or whose icon is not a string of 1 to 8 characters (`count` counts UTF-16 units, so a long emoji sequence can be refused).
- Existing icons are never overwritten.

**Fragile.**
- **Arity bug.** `sgen` calls `(add-icons domain schema extra provider model)` ([`schema_gen.clj:229`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L229)). `add-icons` is declared `[domain schema & {:keys [provider model] ...}]` ([`schema_gen.clj:213`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L213)), which expects keyword pairs. The call passes three positional values after `schema` (`""` or the extra text, `:anthropic`, `nil` or a model string). That is an odd count, so Clojure's keyword-argument destructuring should throw `IllegalArgumentException` ("No value supplied for key"). If so, every `sgen` call fails after phases 1 and 2 have already been paid for, and the handler reports `Generation failed: ...`. **Read from the code, not executed.** The fix would be `(add-icons domain schema :provider provider :model model)`.
- The `extra` instructions are not used by this prompt even if the call were fixed; the `{{extra}}` variable is absent from it.
- `design/cost.md` and `design.md` §2 describe two calls per generation; the code has three.

---

## 4. add-doc (not called by the app)

**Purpose and trigger.** Add documentation strings to kinds, attributes and enum values that lack them. A REPL helper ported from the alzabo prototype. No caller in `src/`. Call at [`schema_gen.clj:139`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L139).

**Model and settings.** As usage 1, default `max-tokens` (4096).

**The prompt.** Two user messages ([`schema_gen.clj:132-136`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L132-L136)). The first uses `format` with `%s`.

Message 1:

> Given this Alzabo schema for the ***«domain»*** domain, add documentation to each kind, attribute, and enum value if it doesn't already exist

Message 2:

> schema: ***«the whole schema, printed with print-str»***

**Answer format.** Free text; the code returns it as is.

**Inputs and outputs.** In: domain, schema. Out: the model's raw reply string. Nothing is stored or merged.

**Guards.** None, by design: the source comment says the model tends to elide unchanged parts with "..." so the reply needs hand-merging.

**Fragile.**
- A 4096-token limit is smaller than most generated schemas (`design/cost.md` reports a 30 KB schema for one domain), so the reply is likely to be cut off for any real schema. `:stop-reason` is not checked.
- The keyword arguments here are declared correctly; only `add-icons` has the call mismatch.

---

## 5. improve-doc (not called by the app)

**Purpose and trigger.** Rewrite existing documentation strings to be more readable and return a new schema. REPL helper, no caller in `src/`. Call at [`schema_gen.clj:156`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L156).

**Model and settings.** As usage 4.

**The prompt.** Two user messages ([`schema_gen.clj:149-153`](https://github.com/hyperphor/ontogeny/blob/main/src/clj/hyperphor/ontogeny/schema_gen.clj#L149-L153)).

Message 1:

> Given this Alzabo schema for the ***«domain»*** domain, improve the documentation string for each kind, attribute, and enum value, make it more human readable. Return a new improved schema in the same format

Message 2:

> schema: ***«the whole schema, printed with print-str»***

**Answer format.** The prompt asks for "a new improved schema in the same format"; the code returns the raw text and parses nothing.

**Inputs and outputs.** As usage 4.

**Guards.** None.

**Fragile.** Same output-size limit as usage 4, and here the prompt asks for the whole schema back, so truncation is more likely to produce invalid EDN.

---

## Gaps and risks

- **Not executed.** No Java runtime was available, so every claim here comes from reading code. In particular the `add-icons` arity failure is a prediction from Clojure's keyword-argument rules; running one `sgen` call (or `(schema-gen/add-icons "x" {:kinds {}} "" :anthropic nil)` at a REPL) would confirm it.
- **Prompt check was done with a substitute script.** The skill's `check_prompts.py` only parses Python. A throwaway script (not in the repo) extracted the Clojure string literals at `schema_gen.clj` lines 19-20, 78-82, 98-107, 132-136, 149-153 and 176-182 and confirmed all 19 fragments of 25+ characters appear in the blockquotes above (it fails when a word is altered). Text built with `str` / `pr-str` at runtime is shown as placeholders and was checked by eye. The `find_llm_calls.py` scanner also found nothing here, because it does not read Clojure; the call sites were found by reading `schema_gen.clj` and grepping `src/` for `ellum`.
- Library behaviour (defaults, no retry, template expansion) comes from the `ellum 0.1.3` and `multitool 0.3.4` jars in `~/.m2`. `project.clj` pins ellum but I did not confirm which multitool version the build resolves (`~/.m2` holds 0.3.0, 0.3.3 and 0.3.4).
- Provider output limits (the `max-tokens 120000` problem with OpenAI) are from general knowledge of those APIs, not from the repo.
- Not read: Alzabo's renderer (`com.hyperphor/alzabo`) and the contents of generated schemas on disk.
- Files not containing a model call were read at the level of "does it call one": `core.clj`, `directory.clj`, `paths.clj` by grep only, `doc_gen.clj` and `handler.clj` in part or in full.
