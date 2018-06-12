# Minutes

* AB – Achim Berndzen
* AN – Ari Nordström
* DM – David Maus (Mo)
* ES – Erik Siegel
* GB – Geert Bormans
* GI – Gerrit Imsieke
* JK – Jirka Kosek  (Mo)
* JS – Jorge Sanchez
* MR – Matthieu Ricaud-Dussarget (Mo)
* NW – Norman Walsh

Kindly hosted by MarkLogic’s UK office. Special thanks to Lorraine Bylett.

## Monday June 11

(with additions made on Tuesday June 12)

### Status

* Some progress on the spec/issues
* Not much progress in Calabash / 70-ish % implemented in Morgana
  * Import mechanisms, variables in the header roadblocks for AB (among others)

### Review Minutes from Prague 2018

* superficially skimming them

### Working group procedures

* AB is missing timely replies 
* NW: make rule that people (at least the editors) reply within 48 hrs 
* Consensus: Point to important issues also on the mailing list (xproc-dev@w3.org)

### Maps

#### Keys

AB: Keys must be QNames all the time (a union type of QName and string is not supported by Saxon HE)

ES, NW: It should be possible to use strings. 

See discussion in https://github.com/xproc/3.0-specification/issues/268 (related: https://github.com/xproc/3.0-specification/issues/371 for `p:document-property`)

Use `map(*)`, silently ignore any keys but string (with or without colon, no bindings apply) or QName.

GI: Introduce a function `p:simple-map()` that will convert colonized strings into QNames and pass non-colonized strings unaltered

NW: This should be done by the processor automatically. There will be an official function, JK proposes `p:infer-qnames()`, NW proposes `p:force-qname-keys()`. This function will drop any non-string/non-QName key and make QNames of strings, using in-scope bindings. It will raise errors on colonized strings if there is no binding in scope for a thing that looks like a prefix.

If a step, as per its signature, expects a map from QName to anything, this function will be applied to any supplied option. 

Consensus on `p:force-qname-keys()` as described here.


#### content-type attribute

https://github.com/xproc/3.0-specification/issues/385

Consensus

### JSON

https://github.com/xproc/3.0-specification/issues/392

Can be stored into a variable when `fn:parse-json` is applied.

But returns empty node when accessed as a document. Use `p:json($doc)` to access them (AB’s proposal), or let maps (and other items) flow through a pipeline (NW’s preference, for better ease of use).

Name it `p:json()`. Preliminary consensus, dissenting opinion by AB who’d prefer `p:get-json()`.

In addition, `p:cast-content-type` should be able to turn JSON to the XML representation that `fn:json-to-xml` would produce.

AB: Do we specify for `p:inline`: If content type is `text/json`, then an inlined `{p:json(.)}` item will be returned as a JSON document if . is a JSON document. 

Or create a step `p:json-document` that accepts an item as the `json` option and outputs a JSON document. (See NW’s notes and [`fn:json-to-xml()`](https://www.w3.org/TR/xpath-functions-31/#func-json-to-xml) for the `parameters` option.)

The latter proposal is consensus.

### RDF Graph as a document type

See NW’s notes

Use `p:cast-content-type` to normalize any RDF input to `application/rdf+xml` (encourage implementors to normalize to Jena’s normalized XML format).

SPARQL steps should be specified in a separate spec as optional steps, but with the `p` namespace prefix.


### Character Maps

See NW’s notes

### Variables everywhere

See NW’s notes

### Import mechanism

See NW’s notes

### Test suite

See NW’s notes

### Review issues list

See individual status/label changes and comments

##### Tunneling

https://github.com/xproc/3.0-specification/issues/291

Do we really need to disallow `required="true"` when `tunnel="true"`? Yes, in order to be able to carry out static analysis.

Given the complexity and the fact that you can stuff the many options into a map, you can (and have to) pass the map to every invocation on the stack. Additions in between can be done by `map:merge()`.

Tunneling deferred to 3.1 if it’s still desirable.

## Tuesday June 12

### Globbing

See discussion on https://github.com/xproc/3.0-specification/issues/325

Globbing on p:load, p:document and p:http-request?
Globbing incompatible with URLs

#### p.directory-listing

include-filter, exclude-filter match URIs relative to the base dir. 

Sequences of xs:strings (no parsing of space-separated strings necessary)

All URIs that are matched against will start with a slash, all directories end with a slash

Include first, then exclude

Add boolean recursive option.

Have another step `<p:load-directory-list>` that returns the matching documents as a sequence.

Do away with globbing.

See NW’s notes

##### Same approach for `p:unarchive` (or unzip)?

See https://github.com/xproc/steps/issues/4

Harmonize Martin’s proposal with the filtering options described above and with Achim’s proposal in http://markupuk.org/webhelp/#ar10s03.html

Some of the proposed parameters should become options (list-only for ex.)

Zip is the only required format.

`list-only`: result port will be empty, manifest is a `c:directory-list` that can be used as a manifest for archiving the data again.

### XPath expressions in options

For options declared as XPathExpression, or XSLTMatchPattern, and for options of type `map()` or `array()`

### Step Library



#### Validation

Look at MR’s [unified report format](https://github.com/xproc/3.0-specification/issues/397) later.

All should have a report port.

GI: Dual output formats, SVRL and `c:errors`, served us well so far. Ideally attach a `@xpath` attribute to `c:errors/c:error` (le-tex to submit their Jing patch to jing-trang).

No generic/universal validation step yet. Possibly write one in XProc, also for validating according to the `xml-model` PIs.

#### Standard Library

Eventually agree on standard library steps written in XProc (not in the p namespace) and ship it with the processors.

#### Text value templates

Missing: Create maps from TVTs that result in JSON: https://github.com/xproc/3.0-specification/issues/398

##### Reading HTML

Normally as binary, but maybe provide [a parameter to `p:load`](https://github.com/xproc/3.0-specification/issues/400). Otherwise, `p:cast-content-type` to application/xhtml+xml.



### Next meeting(s)

Sept. 5/6, probably Leipzig

### Goals/Timeline for delivery

Core spec finished by then. [List of open core step issues](https://github.com/xproc/3.0-specification/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+-label%3Aconsensus-reached+-label%3Adeferred-to-4.0+-label%3Aduplicate+-label%3Ablocked+)

AB tries to implement the core spec in Morgana by then

Phone conferences every 2 weeks. Next on June 28. [Hangout link](https://hangouts.google.com/hangouts/_/calendar/bm9ybWFud2Fsc2hAZ21haWwuY29t.52n8sh0uqt10h57hvp7rkljbge?authuser=0)

Discuss step library (including validation) in Sept.


