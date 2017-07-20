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
**[Proposed]** 

### Read Work URL
**[Proposed]** 
A link to the work's main reader view on FromThePage.
```
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841",
         "format": "text/html",
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Work",
         "label": "Read this work."
      },
```

### Table of Contents URL
**[Proposed]** 
A link to the work's table of contents on FromThePage.
```
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/contents",
         "format": "text/html",
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Table-of-Contents",
         "label": "Table of Contents"
      },
```

### Originating `related` Properties
**[Proposed]** 
If a work has been imported from a IIIF manifest, any `related` properties from that manifest will be re-presented here.  The contents of these properties will reflect the originating manifest's state when it was imported.


## Sequence-level `rendering`
**[Proposed]** 
*The `rendering` property is placed under the default `sequence`, not directly under the manifest.*

### Verbatim Plaintext
**[Proposed]** 
A verbatim plaintext version of the work will be available at this URL.  This plaintext file will represent line breaks with single newline, paragraph breaks with a double newline, and page breaks with a triple newline.  It will contain the verbatim text, with all formatting, emendation, and subject linking stripped out.
```
      {
         "@id": "https://fromthepage.com/export/plaintext?work_id=11&transform=verbatim",
         "format": "text/plain",
         "profile": "https://tools.ietf.org/html/rfc6129",
         "label": "Verbatim Plaintext"
      },
```
 
### TEI-XML
**[Proposed]** 
```
      {
         "@id": "https://fromthepage.com/export/tei?work_id=11",
         "format": "application/tei+xml",
         "profile": "https://tools.ietf.org/html/rfc6129",
         "label": "TEI XML"
      },
```

A TEI-XML export of the work will be available at this URL, identical to that available in the FromThePage UI under the Export tab.


## `seeAlso`
### Verbatim Plaintext
**[Proposed]**
### Emended Plaintext
**[Proposed]**
### Plaintext for full-text search
**[Proposed]**
### TEI-XML
**[Proposed]**


## `service`
### TEI-XML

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
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Read this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/transcribe/4532",
         "format": "text/html",
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Read-Page",
         "label": "Transcribe this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/transcribe/4532",
         "format": "text/html",
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Correct-Page",
         "label": "Correct this page."
      },
      {
         "@id": "https://fromthepage.com/nlthomas/utsa-james-morgan-papers/1-24-houston-sam-30-july-1841/translate/4532",
         "format": "text/html",
         "profile": "https://github.com/benwbrum/fromthepage/wiki/IIIF-Profiles-Translate-Page",
         "label": "Translate this page."
      },
```
*Note that translation is only available if the project owner has set the work to enable translation.  Note also that only one of "Correct this page" or "Transcribe this page" will be present, depending on whether a work is set for OCR correction versus manuscript transcription.*
# Web Annotations

At present the only 

## Transcripts
### Verbatim plaintext
A verbatim plaintext version of the page.  The annotation body represents line breaks with single newline and paragraph breaks with a double newline.  It contains the verbatim text, with all formatting, emendation, and subject linking stripped out.
**[Deprecated]**
```
{
  "@context": "http://iiif.io/api/presentation/2/context.json",
  "@id": "https://fromthepage.com/iiif/4532/list/transcription",
  "@type": "sc:AnnotationList",
  "resources": [
    {
      "@type": "oa:Annotation",
      "motivation": "sc:painting",
      "on": "https://fromthepage.com/iiif/99/canvas/4532#xywh=0,0,2397,2997",
      "resource": {
        "@id": "plaintext_export_for_4532",
        "@type": "cnt:ContentAsText",
        "format": "text/plain",
        "chars": "\n        Cedar Point\n 30th July 1841\n\n\n My dear Colonel\n\n\n We felt the most painful\n anxiety for Mrs Lee on your voyage\n up yesterday, aware as we were of\n her great timidity on water.  I thought\n Mother and Mrs Houston would have\n gone into fits to see the Boat top and\n dive in the breakers.  Of course you\n reached home safe with your preci\n -ous charge.  Don't let it deter the\n Madam from coming to see us in\n future.  The Ladies salute Mrs Lee\n and the dear little Lee, with their\n best respects, to Col Morgan!\n\n\n I send you No 2, of \"Truth,\" and\n as it is interlined so much, I hope\n you will have it copied, corrected\n and if you can, hand it to Baker\n\n\n      "
      }
    }
  ]
}
```

**[Proposed]**
```
{
  "@context": "http://iiif.io/api/presentation/2/context.json",
  "@id": "https://fromthepage.com/iiif/4532/list/transcription",
  "@type": "sc:AnnotationList",
  "resources": [
    {
      "@type": "oa:Annotation",
      "motivation": "TODO",
      "on": "https://fromthepage.com/iiif/99/canvas/4532",
      "resource": {
        "@id": "plaintext_export_for_4532",
        "@type": "cnt:ContentAsText",
        "format": "text/plain",
        "chars": "\n        Cedar Point\n 30th July 1841\n\n\n My dear Colonel\n\n\n We felt the most painful\n anxiety for Mrs Lee on your voyage\n up yesterday, aware as we were of\n her great timidity on water.  I thought\n Mother and Mrs Houston would have\n gone into fits to see the Boat top and\n dive in the breakers.  Of course you\n reached home safe with your preci\n -ous charge.  Don't let it deter the\n Madam from coming to see us in\n future.  The Ladies salute Mrs Lee\n and the dear little Lee, with their\n best respects, to Col Morgan!\n\n\n I send you No 2, of \"Truth,\" and\n as it is interlined so much, I hope\n you will have it copied, corrected\n and if you can, hand it to Baker\n\n\n      "
      }
    }
  ]
}
```

### HTML
**[Proposed]**
### TEI Snippet
**[Proposed]**
## Translations
**[Proposed]**

## Notes