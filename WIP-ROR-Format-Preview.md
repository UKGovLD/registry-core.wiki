**This is a preview of an upcoming feature**

# ROR Format & INSPIRE

You can configure and access descriptors for your registry and its registers in ROR (Register of Registers) format.
This can be used to conform with the [INSPIRE](http://inspire.ec.europa.eu/registry) registry federation scheme. 

The ROR format rendered by the registry is similar to the RDF/XML format, but the document it produces is flattened
rather than hierarchical.
In particular, resources of type `skos:Concept` and `skos:ConceptScheme` are rendered as
root elements of the document.

ROR format is available for all registers through the usual content negotiation; set the `Accept` header to
`application/x-ror-rdf+xml` or set the `format` query parameter to `ror`.
If you are using the latest version of `registry-config-base`, you can access this format through the register UI by
clicking on "Download" and selecting the format.

