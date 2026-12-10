# gUFO-RDFa

A gUFO specification ontology of RDFa Core 1.1 and the host-language RDFa recommendations of 17 March 2015. Namespace `https://hiltonroscoe.com/ns/gufo/rdfa#`. Turtle prefix `rdfa`.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned W3C Recommendations under `references/` remain under the W3C document license.

Modeled editions:

- RDFa Core 1.1, Third Edition, 17 March 2015
- RDFa Lite 1.1, Second Edition, 17 March 2015
- HTML+RDFa 1.1, Second Edition, 17 March 2015
- XHTML+RDFa 1.1, Third Edition, 17 March 2015

The clause map is `docs/clause-map.md`. The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes.

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`.

Definitions in the Turtle are original wording. `rdfa:specQuote` is declared and unused.

Sibling checkouts supply the imports the gate resolves: `../gufo-markup`, `../gufo-html`, and `../gufo-rfc7303-xmlmedia`. `ci/upstream.lock` names those repositories at their default branch.

```
references/                    the four 17 March 2015 recommendations
ontology/foundational.ttl      spine. Imports gUFO and markup
ontology/host-html.ttl         HTML+RDFa narrowing. Imports the HTML elements module
ontology/host-xhtml.ttl        XHTML+RDFa document. Does not subclass an HTML5 document
ontology/alignment.ttl         markup:alignsWith only. Does not import XML, Namespaces, or HTML
ontology/references.ttl        citation records. Not loaded by the gate
ontology/clauses.ttl           section manifest
ontology/coverage.ttl          one Coverage- entry per leaf
eventb/rdfa-walk/              Camille source for the host-element walk
eventb/behavior-coverage.ttl   Event-B coverage rows
```

Event-B source is Camille text. The Rodin save is produced by the build and is not committed.
