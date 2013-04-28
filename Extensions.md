These notes cover additional features that are not yet part of the API specification. They are, or are planned to be, implemented in the proof-of-concept system and may be added to the main API in the future.

## Contents

   * [Graph annotations](Extensions#graph-annotations)

## Graph annotations

In the normal API a managed entity is a resource with associated properties (a closed bounded description). There are circumstances where we would like to be able to store a complete graph that describes multiple resources without have to create tracked item registrations for each of the contained resources. For example, we would sometimes like to be register a complete Ontology (using #-URI patterns) with the Ontology itself corresponding to the managed entity.

We support this through the `?graph` flag which enables us to register a complete graph as a payload. To cater for the lack of unique root a graph must be registered through a PUT directly to the entity uri.

Action | URI | Payload | Response
---|---|---|---
PUT | `/register/entity?graph` | RDF graph containing some assertions about `/register/entity` | 201 if the graph is successfully created

In some circumstances the graph of the entity is a merged of several sources. This particularly arises in the case of data set registration where we want to trigger additional analyses which enrich the registered data set description. We facilitate this by providing the option to name registered graphs.

Action | URI | Payload | Response
---|---|---|---
PUT | `/register/entity?graph=name` | RDF graph containing some assertions about `/register/entity` | 201 if the graph is successfully created
GET | `/register/entity` | | The merge of all stored graphs describing the entity.

