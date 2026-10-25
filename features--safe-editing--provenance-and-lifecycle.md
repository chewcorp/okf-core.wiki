# Provenance and lifecycle
Active contributors: Russell

Focused metadata helpers record source identities, generation, verification and lifecycle state without hand-editing YAML. They produce inspectable plans or plan-and-apply results, inheriting the same concurrency and compatibility envelope as content patches.

## Purpose and API layout

`src/okf_core/patching.py` contains both `plan_*` functions and convenience wrappers that immediately apply their plans. A planned no-op preserves original content; a real update uses the canonical frontmatter merge described in [Content patches](features--safe-editing--content-patches). Other top-level fields and the Markdown body's meaning are not the target of these operations.

| Planner in `src/okf_core/patching.py` | Apply wrapper | Field/operation |
| --- | --- | --- |
| `plan_source_upsert` | `source_upsert` | Append a source if its identity is new |
| `plan_stamp_generated` | `stamp_generated` | Replace `generated` |
| `plan_stamp_verified` | `stamp_verified` | Append a verification event |
| `plan_stamp_status` | `stamp_status` | Set lifecycle status |
| `plan_stamp_stale_after` | `stamp_stale_after` | Set an absolute calendar date |

These APIs record assertions; they do not fetch sources, authenticate actors, perform verification, schedule reviews or automatically transition status. Their implementation only validates inputs and constructs document changes (`src/okf_core/patching.py` (lines 556–1205)).

## Source identity, not record merging

`plan_source_upsert(bundle, path, source)` validates the candidate before reading the document. `source` must be a mapping with a nonempty string `resource`; non-null `id` must be a nonempty string. Candidate `id=None` is treated as omitted. Existing `sources` must be a list of similarly shaped entries; an absent field starts as an empty list. An existing `id: null` is retained rather than normalized away. See `src/okf_core/patching.py` (lines 556–737) and `tests/test_source_upsert.py`.

Identity is **`id`, falling back to `resource`, independently for each entry**:

- Same identity means a complete no-op, even if the candidate supplies a different URL, title or other fields. This API does not merge into an existing record.
- A new identity appends at the end, retaining prior entries' values and ordering.
- An existing entry with `id: guide` and `resource: https://example.test/a` does not automatically match a resource-only candidate for that URL; their identities are `guide` and the URL.
- The comparison uses the resulting strings directly; there is no separate tagged namespace for IDs versus resource strings.

Candidate and existing source extras, including `title`, `author`, `usage_count`, `last_modified` and per-entry `usage_window`, are not interpreted by the source-specific validator. The shared top-level `usage_window` sibling is not read or updated. A changed proposal still passes the generic YAML mutation-value checks, so optional metadata is not an unlimited arbitrary-Python-object channel. Evidence: `tests/test_source_upsert.py` (lines 77–118,123–190,214–291).

The planner builds the updated list inside the callback of `plan_document_change_from_reader` in `src/okf_core/change_envelope.py`, using the same content that establishes the hash baseline. A successful append may reformat the YAML block, including the targeted `sources` value; preservation of existing records is semantic, not preservation of each entry's source bytes/comments.

**Attribution is separate.** The upsert validator checks nonempty IDs, not the `[A-Za-z0-9-]+` footnote-label charset. Attribution checking in `src/okf_core/attribution.py` and `docs/decisions/0003-attribution-footnote-label-charset.md` owns that narrower convention. Adding a source does not insert its claim citation or prove attribution consistency; see [Discovery and validation](features--discovery-and-validation).

## Generation and verification

Actors accept `<producer>/<version>`, `human:<id>` or `process:<id>`; segments must be nonempty and whitespace-free. The producer/version alternative disallows extra `/` and `:`. Timestamp inputs accept native datetimes or ISO strings, including trailing `Z`/`z`; offset-naive inputs and bare dates are rejected. Omitting `at` uses current UTC time, so repeated default-time stamps are not generally identical operations. See `src/okf_core/patching.py` (lines 745–852) and actor/time property tests in `tests/test_stamping.py`.

`plan_stamp_generated` fully replaces `generated` with `{by, at}`. It does not separately validate a malformed old `generated` record before replacing it. A matching complete value is a semantic no-op; an existing record with additional keys differs and is replaced. See `src/okf_core/patching.py` (lines 904–958) and `tests/test_stamping.py` (lines 504–594).

`plan_stamp_verified` instead validates existing history before appending:

1. An absent `verified` starts as an empty list.
2. A single mapping shorthand is treated in memory as a one-element list.
3. Every existing event must have valid `by` and `at`.
4. The same `(by, at)` pair is a no-op, even if the stored shape is the single mapping shorthand.
5. A new event appends and writes list form, including for a first event.

Identity is not actor alone: the same actor at a different time is another event. These comparisons use normalized datetime values, so equivalent aware instants can compare equal despite differing textual offset notation. See `src/okf_core/patching.py` (lines 1036–1205) and `tests/test_stamping.py` (lines 646–807).

A current scope limit matters for extensions: existing verification entries are normalized into fresh **`{by, at}` dictionaries only** by `_validate_verified_entry` in `src/okf_core/patching.py` (lines 1134–1152). Extra per-event keys survive an identical-event no-op because the original content is returned; they are not carried into a newly appended list. Do not promise arbitrary per-event extension preservation on this path.

## Lifecycle fields

`plan_stamp_status` accepts exactly `draft`, `stable` or `deprecated`, with no transition graph. `plan_stamp_stale_after` accepts a date or parseable ISO date string and rejects datetimes rather than silently dropping time-of-day. It writes an absolute date, not a duration or timer. Each delegates to the shallow merge, making an equal typed value a no-op. See `src/okf_core/patching.py` (lines 961–1033).

These setters do not enforce cross-field policy. For example, marking a note stable does not require verification here, and a stale-after stamp does not deprecate it. Such policy belongs to consumers or validation workflows, not to these field writers.

## Modification entry points and tests

Keep metadata derivation inside the same-read callback, especially for append-like lists. Add tests distinguishing replacement from historical append, malformed existing data, typed no-ops and stale apply conflicts. Freeze time for default-now behavior; the temporal normalization helpers in `src/okf_core/patching.py` intentionally handle date/datetime subclasses used by frozen-clock tests.

| Key source file | Contract/test pointer |
| --- | --- |
| `src/okf_core/patching.py` | Source/stamp validators, identity rules and plan/apply wrappers |
| `src/okf_core/change_envelope.py` | [Filesystem safety and conflict behavior](features--safe-editing) |
| `tests/test_source_upsert.py` | Identity, optional metadata, one-read and conflict tests |
| `tests/test_stamping.py` | Actor/date properties, frozen-clock no-ops, history and replacements |
| `src/okf_core/attribution.py` | Separate source-to-footnote validation |

Related: [Markdown engine](systems--markdown-engine), [Change plans](primitives--change-plans), [Data models](reference--data-models), [Search and linking](features--search-and-linking).
