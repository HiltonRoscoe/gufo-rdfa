# RDFa Core 1.1 and Host-Language RDFa

Modeled editions, all 17 March 2015:

- RDFa Core 1.1, Third Edition
- RDFa Lite 1.1, Second Edition
- HTML+RDFa 1.1, Second Edition
- XHTML+RDFa 1.1, Third Edition

Pinned copies:

- `references/rdfa-core-1.1-20150317.html`
- `references/rdfa-lite-1.1-20150317.html`
- `references/html-rdfa-1.1-20150317.html`
- `references/xhtml-rdfa-1.1-20150317.html`

No corrigendum or erratum is in force for these four recommendations. Earlier family members are citation rows, not pinned HTML: RDFa Syntax (14 October 2008), RDFa Core 1.1 (7 June 2012), RDFa Core 1.1 Second Edition (22 August 2013), RDFa Lite 1.1 (7 June 2012), and HTML+RDFa 1.1 (22 August 2013).

The ontology license is CC BY 4.0. The pinned recommendations remain under the W3C document license. `copyright-policy` is `w3c`.

A section id that occurs in more than one pinned file is one clause. The provision table uses that id, so the registry cannot split it.

## Reference decisions

gUFO and markup are imports of the spine. They are not rows in this table.

| Cited construct | Decision | Where it is written |
|---|---|---|
| RDF 1.1 Concepts, Semantics, and XML Syntax, 25 February 2014 | T4. No repository is loaded. No graph, triple, IRI, blank node, literal, or datatype class in this namespace. | `ontology/references.ttl`. Processing leaves that emit those products are `recorded` and name `https://hiltonroscoe.com/ns/gufo/swstack#`. |
| OWL 2, Second Edition, 11 December 2012 | T4. Vocabulary-expansion entailment is not re-axiomatized. | `ontology/references.ttl` |
| XML 1.0 Fourth Edition, 16 August 2006 | T2. `https://hiltonroscoe.com/ns/gufo/xml#` models the Fifth Edition, 26 November 2008. No import and no subclass. | Alignment of `rdfa:HostElement` with `xml1:Element` |
| Namespaces in XML 1.0 Third Edition, 8 December 2009 | T5. Editions match `https://hiltonroscoe.com/ns/gufo/xmlns#`. A CURIE is not a QName. No import. Some ordinary CURIEs are also QNames, so the classes are not disjoint. | Alignment of `rdfa:Curie` with `xmlns:QName` |
| Namespaces in XML 1.1 Second Edition, 16 August 2006 | T2 against the 1.0 model. Cited by the HTML and XHTML host recommendations. No import. | `ontology/references.ttl` |
| HTML5, 28 October 2014 | T5. Editions match. An HTML+RDFa document is an HTML document. An RDFa attribute on that document is an HTML attribute. A core attribute is not: an RDFa attribute on a non-HTML host does not inhere in an HTML element. | `ontology/host-html.ttl` imports `https://hiltonroscoe.com/ns/gufo/html#elements` |
| XHTML+RDFa document | New subkind of the host document. Not an HTML5 document and not an XHTML-syntax HTML5 document. | `ontology/host-xhtml.ttl`. Alignment with `html:XhtmlSyntaxDocument` |
| RFC 3987, January 2005 | T5. Editions match `https://hiltonroscoe.com/ns/gufo/iri#`. IRI resolution stays there. No import and no IRI class here. | `ontology/references.ttl` |
| XSD 1.1 Datatypes, DOM Level 1 and Level 2, RFC 2119 | T4 citation. Lexical forms use `xsd:string` only as a literal range. Requirement levels stay in markup. | `ontology/references.ttl` |
| RDFa Lite 1.1 Second Edition | A role of the host document, not a second language. The core role enumeration is not extended. | `rdfa:RdfaLiteDocument` |
| Earlier RDFa editions | T2 against this ontology's 2015 modeled string. Not pinned. | `ontology/references.ttl` |

`markup:alignsWith` is stated only in `ontology/alignment.ttl`. That module does not import XML, Namespaces, or HTML.

## Modules

| Phase | Module | What it classifies |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Recommendation, RDFa language, host language, processor, processing event, evaluation context, host document, host element, XML+RDFa document, attributes, roles, CURIE, term, prefix and vocabulary mappings, incomplete triple, list mapping, constraint, violation |
| P2 | same spine | Attribute syntax, white space, CURIE and term syntax, Lite role |
| P3 | same spine, plus `eventb/rdfa-walk/` | The sequence step. Before: visiting the current host element. After: the context has advanced. The RDF term is not a variable. |
| P4 | `ontology/host-html.ttl`, `ontology/host-xhtml.ttl` | HTML+RDFa document, element, and attribute. XHTML+RDFa document. |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are `https://hiltonroscoe.com/ns/gufo/coverage#`.

A before/after sentence of the processing sequence is not a new class. The walk is `rdfa:RdfaProcessing` and the Camille machine `RdfaWalkM`. Steps whose after-state is a triple, graph, blank node, or literal are Event-B rows with status `recorded` and claim `not-imported`.

Closed core roles, and no others: about, content, datatype, href, inlist, prefix, property, rel, resource, rev, src, typeof, vocab.
