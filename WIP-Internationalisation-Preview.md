**This is a preview of an upcoming feature**

# Registry Internationalisation

## Language Negotiation

The registry's language negotiation is based on the `Accept-Language` header that is supplied by the request.
This is usually set by the user's browser.
However, users can also override their default language by selecting a language on the UI (if available),
or supplying the `lang` query parameter, with a [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes)
language code as its value.

The labels and descriptions of items in the registry are rendered in the user's chosen language, if an appropriately language-tagged value is available.
Otherwise, they are rendered in an arbitrary default language (usually English).

## Configuration

### Supported languages

You can configure a set of languages that are supported by your registry by adding them to the `/system/language` system register,
which contains items of type `dbo:Language` (you may need to add the [prefix](#Prefix-Definition) to your `system/prefixes` system register).
This is necessary to enable language selection through the user interface.

| Prefix | Value |
|--------|-------|
| `dbo` | http://dbpedia.org/ontology/ |

Each supported language must have an [ISO 639-1](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) language code, given by the `dbo:languageCode` property.
You can also set labels for the language, given by `rdfs:label`, which will be displayed on the user interface.
The labels will be displayed in their corresponding language, if available, so you should include language tags on the label values.

| Property | Definition |
|----------|------------|
| `dbo:languageCode` | The two-letter ISO 639-1 language code. |
| `rdfs:label` | The user-friendly label which the language is known by. |

You must also configure the language management feature by defining the necessary components in your `app.conf`,
and setting the `languageManager` property on your `Registry` component (usually `registry.languageManager`).

```properties
langConfig = com.epimorphics.registry.language.LanguageRegister

langManager = com.epimorphics.registry.language.MultiLanguageManager
langManager.config = $langConfig

registry.languageManager=$langManager
```

### Cookies

You can store the user's preferred language as a cookie in their browser by setting the `useCookies` property on your
`MultiLanguageManager` component (usually `langManager.useCookies`).
The cookie is stored as `registry-pref-lang` and is updated whenever the user selects a language on the UI or supplies
a language query parameter.

This feature is disabled by default.

#### Note

If you enable language cookies, then you must take whatever measures are necessary to inform users that your registry site uses cookies
for this purpose, and that by using the registry they agree to those cookies.

You may do this by modifying the default UI templates provided in [registry-config-base](https://github.com/UKGovLD/registry-config-base).

#### Example

```properties
langConfig = com.epimorphics.registry.language.LanguageRegister

langManager = com.epimorphics.registry.language.MultiLanguageManager
langManager.config = $langConfig
langManager.useCookies = true

registry.languageManager=$langManager
```

## Notes

### Prefix Definition
```
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix dbo:  <http://dbpedia.org/ontology/> .
@prefix dct:  <http://purl.org/dc/terms/> .
@prefix vann: <http://purl.org/vocab/vann/> .
@prefix reg:  <http://purl.org/linked-data/registry#> .

<_dbo> a reg:RegisterItem;
    rdfs:label "dbo"@en;
    reg:itemClass owl:Ontology;
    reg:status reg:statusStable;
    reg:definition [ reg:entity dbo: ];
    .

dbo: a owl:Ontology;
    rdfs:label "dbo"@en;
    dct:description "dbo (DBpedia Ontology) prefix registration."@en;
    vann:preferredNamespacePrefix "dbo";
    vann:preferredNamespaceUri "http://dbpedia.org/ontology/";
    .
```