# Minutes

* AB – Achim Berndzen
* AN – Ari Nordström
* DM – David Maus
* ES – Erik Siegel
* GB – Geert Bormans
* GI – Gerrit Imsieke
* JK – Jirka Kosek 
* JS – Jorge Sanchez
* MR – Matthieu Ricaud-Dussarget

## Monday June 11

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

### Character Maps

See NW’s notes

### Variables everywhere

See NW’s notes

### Import mechanism

See NW’s notes

### Test suit

See NW’s notes

### Review issues list

See individual status/label changes and comments

##### Tunneling

https://github.com/xproc/3.0-specification/issues/291

Do we really need to disallow `required="true"` when `tunnel="true"`? Yes, in order to be able to carry out static analysis.

Given the complexity and the fact that you can stuff the many options into a map, you can (and have to) pass the map to every invocation on the stack. Additions in between can be done by `map:merge()`.

Tunneling deferred to 3.1 if it’s still desirable.

### Globbing

See discussion on https://github.com/xproc/3.0-specification/issues/325

Globbing on p:load, p:document and p:http-request.
Globbing incompatible with URLs

#### p.directory-listing

include-filter, exclude-filter match URIs relative to the base dir. 

Sequences of xs:strings (no parsing of space-separated strings necessary)

All URIs that are matched against will start with a slash, all directories end with a slash

Include first, then exclude

Add boolean recursive option.

Have another step `<p:load-directory-list>` that returns the matching documents as a sequence.

Do away with globbing.



The relativ

### Step Library



#### Validation


### Next meeting(s)

#### Goals/Timeline for delivery
