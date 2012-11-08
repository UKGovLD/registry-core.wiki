
//The ebXML Registry standard is a metadata registry standard that supports the registration, maintenance and discovery of both XML- and non-XML artifacts.//

Tangentially relevant. The information model and goals different but the set of APIs supported acts as one source of checklists for UKLocation registry.

=== Features

* Content management
* Standard metadata
* Publish/maintain/discover information artifacts
* federation
* sercured role-based access control with audit trail
* event notification
* both HTTP and SOAP bindings

=== Information model

{{https://raw.github.com/wiki/der/ukl-registry-design/images/ebrim-model.png|model}}

=== Actors

| Registry Operator | An organization that operates an ebXMl Registry and makes it's services available. |
| Registry Administrator | A privileged user of the registry that is responsible for performing administrative tasks necessary for the ongoing operation of the registry. Such a user is analogous to a “super user” that is authorized to perform any action. |
| Registry Guest | A user of the registry whose identity is not known to the registry. Such a user has limited privileges within the registry. |
| Registered User | A user of the registry whose identity is known to the registry as an authorized user of the registry. |
| Submitter | A user that submits content and or metadata to the registry. A Submitter MUST be a Registered User. |
| Registry Client | A software program that interacts with the registry using registry protocols. |
