*This is a draft document, laying out the design for FromThePage's server-side implementation of the IIIF Presentation API and Web Annotations.  Items marked with **[Proposed]** are not yet implemented.  Items marked with **[Deprecated]** are currently available but likely to be removed.*

# IIIF Collections

TODO

# IIIF Manifests
FromThePage generates a IIIF manifest for each work that is publicly visible.  If the work was imported from a content provider's IIIF manifest, the manifest FromThePage serves is a derivative manifest with a new `@id`.

## `@id`
A URI pointing to this document.  All works have unique `@id` values referring to themselves, including those imported from a IIIF manifest elsewhere.
```
  "@id": "https://fromthepage.com/iiif/99/manifest",
```
## `label`
Label is populated by the work title set in FromThePage.  If the work was imported from a IIIF manifest originally, the work title was initially populated with the originating IIIF manifest.
```
  "label": "1.24 Houston, Sam, 30 July 1841",
```
## `description`
Description is populated by the work description in FromThePage.  

**[Deprecated]** If the work was imported from a IIIF manifest originally, description contains a note pointing the user to the originating manifest.

**[Proposed]** If the work was imported from a IIIF manifest originally, the work description was populated by the description property on the originating manifest.


## `metadata`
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

### Read Work URL

### Table of Contents URL

### Originating `related` Properties
If a work has been imported from a IIIF manifest, any `related` properties from that manifest will be re-presented here.  The contents of these properties will reflect the originating manifest's state when it was imported.


## Sequence-level `rendering`
**[Proposed]** *The `rendering` property is placed under the default `sequence`, not directly under the manifest.*

### Verbatim Plaintext
### TEI-XML

## `seeAlso`
### Verbatim Plaintext
### Emended Plaintext
### Plaintext for full-text search
### TEI-XML


### TEI-XML
## `service`

## `canvas`
For works directly uploaded to FromThePage, each canvas refers to the FromThePgae Image API service and uses a dereferenceable FromThePage canvas `@id`:
```
        {
          "@id": "https://fromthepage.com/iiif/99/canvas/4532",
          "@type": "sc:Canvas",
          "label": "Page 1",
          "width": 2397,
          "height": 2997,
          "images": [
            {
              "@id": "https://fromthepage.com/image-service/4532",
              "@type": "oa:Annotation",
              "motivation": "sc:painting",
              "resource": {
                "@id": "https://fromthepage.com/image-service/4532/full/full/0/native.jpg",
                "@type": "dcterms:Image",
                "format": "image/jpeg",
                "width": 2397,
                "height": 2997,
                "service": {
                  "@context": "http://iiif.io/api/image/1/context.json",
                  "@id": "https://fromthepage.com/image-service/4532",
                  "profile": "http://library.stanford.edu/iiif/image-api/1.1/compliance.html#level2"
                }
              },
              "on": "https://fromthepage.com/iiif/99/canvas/4532"
            }
```

For works imported from a IIIF manifest, each canvas retains its original `@id` and the originating canvas property values for `width`, `height` and image service annotations:
```
        {
          "@id": "https://data.ucd.ie/api/img/ivrla:18727/canvas/ivrla:18728",
          "@type": "sc:Canvas",
          "label": "vol. 1, p. 3",
          "width": 4192,
          "height": 5992,
          "images": [
            {
              "@id": "https://iiif.ucd.ie/loris/ivrla:18728",
              "@type": "oa:Annotation",
              "motivation": "sc:painting",
              "resource": {
                "@id": "https://iiif.ucd.ie/loris/ivrla:18728/full/full/0/default.jpg",
                "@type": "dcterms:Image",
                "format": "image/jpeg",
                "width": 4192,
                "height": 5992,
                "service": {
                  "@context": "http://iiif.io/api/image/2/context.json",
                  "@id": "https://iiif.ucd.ie/loris/ivrla:18728",
                  "profile": "http://library.stanford.edu/iiif/image-api/1.1/compliance.html#level2"
                }
              },
              "on": "https://data.ucd.ie/api/img/ivrla:18727/canvas/ivrla:18728"
            }
          ]
        },
```

### `related`
**[Proposed]**
Links to the FromThePage application pages to read, transcribe, or (if enabled) translate or correct OCR for this page are added to all canvases as `related` properties:
```
   "related": [
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/display/4532",
         "format": "text/html",
         "profile": "benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Read this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/transcribe/4532",
         "format": "text/html",
         "profile": "benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Transcribe this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/transcribe/4532",
         "format": "text/html",
         "profile": "benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Correct this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/translate/4532",
         "format": "text/html",
         "profile": "benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Translate this page."
      },
```
*Note that translation is only available if the project owner has set the work to enable translation.  Note also that only one of "Correct this page" or "Transcribe this page" will be present, depending on whether a work is set for OCR correction versus manuscript transcription.*
# Web Annotations

At present the only 

## Transcripts
### Verbatim plaintext
### HTML
### TEI Snippet
## Translations

## Notes