# Methodology

## Purpose

The aim is to make the book's intellectual material independently inspectable and reusable without reproducing its autobiographical layer. The extraction target was deliberately broad: arguments, observations, distinctions, mechanisms, frameworks, hypotheses, predictions, warnings, tests and useful negative claims were all in scope.

The unit of extraction is an idea that can stand on its own. Repetition in the manuscript was consolidated only when later appearances added no new mechanism, boundary or implication. Where a repeated theme developed materially, it appears as a separate entry and the relationship is noted.

## Source and coverage

The source was `The Hunting Party - Kindle - 0.4.6.epub`, dated 19 August 2026 in its package metadata. The substantive reading pass covered:

- Chapter 1 through Chapter 16
- the afterword
- the manuscript's sources and further reading section

Front matter, contents, acknowledgements, promotional material and the autobiographical "High Volume Life" section were inspected but not treated as substantive source chapters. The source map records every chapter and identifies any chapter that produced no independent abstract entry. The author's biography is maintained separately at [Kempt & Co](https://kemptand.co/chris/).

The source identity, package metadata and file checksum are recorded in [`SOURCE.md`](SOURCE.md). The EPUB is not included in the repository and is expressly excluded from the repository's CC BY 4.0 licence.

## Extraction sequence

The work used five passes:

1. **Structure pass:** identify the EPUB spine, chapter titles and internal XHTML members.
2. **Inventory pass:** record each claim or distinction that could survive removal of the anecdote around it.
3. **Consolidation pass:** merge exact repetitions while retaining changed mechanisms, limits and implications.
4. **Classification and evidence pass:** assign a status and add sources to established material.
5. **Audit pass:** compare the final IDs against every chapter, check privacy, inspect links, prohibit em dashes and confirm that each ID appears in the source map.

## Privacy and abstraction

The ideas, frameworks, predictions and source map exclude personal medical history, private relationships, family material, private workplaces, identifiable local establishments and incidental biographical detail. An anecdote was retained there only as a general mechanism. For example, a scene about a particular organisation becomes an entry about learned responsibility boundaries.

No personal biography is included in this repository. Public figures and public events remain where removing the name would damage verifiability or the idea itself. They include Socrates, Bobby Henderson's published letter and the 2022 P&O Ferries dismissals. Other public names that occur only in the manuscript's source list are retained there as bibliographic records, not as subjects of claims.

Trace anchors were selected to avoid personal information. They are short search strings, not quotations offered as independent evidence.

## Classification rules

### Established

Use when the central proposition is already recognisable as a documented concept, research finding, clinical standard or public fact. The entry must contain an inline source that supports the relevant sentence. An established label does not mean that every interpretation in the entry is settled.

### Synthesis

Use when the manuscript joins two or more known observations into a combined argument, or gives a distinct systems explanation for familiar behaviour. Sources may support components, but the combination is the manuscript's editorial contribution.

### Extension

Use when the manuscript carries a known concept into a new domain, reframes it through a new metaphor or draws a further operational implication. The underlying concept may be established while the extension remains contestable.

### Potentially novel

Use when no close formulation was found in the bounded review and the claim is specific enough to test. This is intentionally cautious. It does not assert exhaustive novelty, academic priority or patentability.

## Evidence standard

Sources serve three different roles:

- **Verification:** confirming a public fact, definition or clinical standard.
- **Anchor:** showing that an established concept exists in a recognisable literature.
- **Boundary:** distinguishing the manuscript's extension from what the source actually establishes.

Wikipedia is suitable for stable orientation, such as the exploration-exploitation dilemma or détournement. It is not the preferred source for clinical guidance, employment events, empirical organisational research or energy use. Those use NICE, NHS, UK Parliament, the International Energy Agency, peer-reviewed work or an originating publication where available.

The inline source is deliberately close to the claim it supports. The bibliography is a convenience index, not a substitute for inline support.

## Trace convention

Each entry uses this form:

> **Trace:** Chapter title, `EPUB/text/chNNN.xhtml`; anchor: "short searchable phrase".

The EPUB has chapter-level section identifiers but not stable paragraph identifiers. Member name plus phrase is therefore more robust than a paragraph number and avoids copying long passages.

## Limits

This is a comprehensive editorial extraction, not a formal systematic review. The potentially novel category is especially provisional. The Hunter and Farmer terms may overlap with existing exploration-exploitation, organisational ambidexterity, vocational-type and personality literatures even where the manuscript's exact combination was not located.

The source manuscript itself is reflective and hypothesis-led. Abstracting it removes useful texture as well as private material. These files should therefore be read as buildable propositions with explicit limits, not as a replacement for the book or as a claim that every idea has equal evidential weight.

No clinical item in this repository is diagnostic or medical advice. In particular, Hyperattention is preserved as the author's working description and is not presented as a recognised diagnosis or replacement for ADHD.
