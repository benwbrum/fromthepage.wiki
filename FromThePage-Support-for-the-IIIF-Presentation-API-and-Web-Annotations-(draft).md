*This is a draft document, laying out the design for FromThePage's server-side implementation of the IIIF Presentation API and Web Annotations.  Items marked with **[Proposed]** are not yet implemented.  Items marked with **[Deprecated]** are currently available but likely to be removed.*

# IIIF Collections

TODO

# IIIF Manifests
FromThePage generates a IIIF manifest for each work that is publicly visible.  If the work was imported from a content provider's IIIF manifest, the manifest FromThePage serves is a derivative manifest with a new `@id`.

## `@id`
A URI pointing to this document.  All works have unique `@id` values referring to themselves, including those imported from a IIIF manifest elsewhere.

## `label`
Label is populated by the work title set in FromThePage.  If the work was imported from a IIIF manifest originally, the work title was initially populated with the originating IIIF manifest.
```
  "label": "1.24 Houston, Sam, 30 July 1841",
```
## `description`
Description is populated by the work description in FromThePage.  

**[Deprecated]**If the work was imported from a IIIF manifest originally, description contains a note pointing the user to the originating manifest.
**[Proposed]**If the work was imported from a IIIF manifest originally, the work description was populated by the description property on the originating manifest.


## 'metadata`
If the work was imported from a IIIF manifest, the `metadata` property contains a single value pointing users to the originating manifest.
```
  "metadata": [
    {
      "label": "dc:source",
      "value": "https://data.ucd.ie/api/img/manifests/ivrla:18727"
    }
  ],
```
## `within`
A pointer to the IIIF collection manifest for the FromThePage collection this work has been added to.  Note that the parent collection may not correspond to a IIIF collection, even when works have been imported from IIIF manifests.

**[Deprecated]**
```
  "within": "https://fromthepage.com/iiif/collection/93",
```

**[Proposed]**
```
  "within": 
    {
      "@id": "https://fromthepage.com/iiif/collection/93",
      "@type": "sc:Collection",
      "label": "Indianapolis Metropolitan Police Department"
    }, 
```
## `related`

## `rendering`
### Verbatim Plaintext
## `seeAlso`
### TEI-XML
## `service`


# Web Annotations

At present the only 

## Transcripts
### Verbatim plaintext
### HTML
### TEI Snippet
## Translations

## Notes