*A survey of providers exposing text in their IIIF manifests conducted April 29, 2022 based on manifests included in Johannes Baiter's (@jbaiter)'s [Mirador Text Overlay code](https://github.com/dbmdz/mirador-textoverlay/blob/main/demo/src/index.js#L5-L11)

# Background
The IIIF Presentation API lists several ways to refer users to textual content, including `rendering` elements, `seeAlso` blocks, and annotation on canvases.  But how are content providers actually implementing these properties to expose human-transcribed text, ALTO OCR, or other formats?

# Survey Results

## Europeana

Sample manifest: https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/manifest
Presentation standard: 2

### References within manifest
Manifests link to text by using annotations referenced by `otherContent` elements

```json
{
   "@type":"sc:Canvas",
   "@id":"https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/canvas/p7",
   "label":"p. 7",
   "height":2048,
   "width":1256,
   "attribution":"Journal historique et littéraire - 1788-09-01 - https://www.europeana.eu/item/9200396/BibliographicResource_3000118436165. National Library of Luxembourg. Public Domain Mark - http://creativecommons.org/publicdomain/mark/1.0/",
   "images":[
      {
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"dctypes:Image",
            "@id":"https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg",
            "format":"image/jpeg",
            "service":{
               "@context":"http://iiif.io/api/image/2/context.json",
               "@id":"https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007",
               "profile":"http://iiif.io/api/image/2/level1.json"
            }
         },
         "on":"https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/canvas/p7"
      }
   ],
   "otherContent":[
      "https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/annopage/7"
   ]
}
```

#### Analysis
All canvases contain an `otherContent` element; some links return 404 codes (presumably for canvases containing no text).



### AnnotationList contents
#### Example
Example AnnotationList: https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/annopage/7

```json
{
   "@context":[
      "http://iiif.io/api/presentation/2/context.json",
      "https://www.europeana.eu/schemas/context/edm.jsonld"
   ],
   "@id":"https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/annopage/7",
   "@type":"sc:AnnotationList",
   "resources":[
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/bd9038eb741a7e45d403a3195c084cfe",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Page",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg"
         ]
      },
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/82bb059565169f02e407eb4582d3a60d",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Word",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=0,1"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=957,301,19,32"
         ]
      },
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/d12aee09cc98462464a6b1567da884a6",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Line",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=0,1"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=957,301,19,32"
         ]
      },
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/3b45229ea81c1a146d741803f5d4cd24",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Block",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=0,1"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=951,288,32,52"
         ]
      },
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/968a28a5129ddb1ad069dd36a34d9ab0",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Word",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=2,4"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=483,305,22,22"
         ]
      },
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/bfdbfc56744f554d183c3c42e18dadc9",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Word",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=5,14"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=526,297,149,37"
         ]
      },
...
      {
         "@id":"https://data.europeana.eu/annotation/9200396/BibliographicResource_3000118436165/5e4cb0df7cc71ad293d33361bca7b21b",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "dcType":"Block",
         "resource":{
            "@id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=1584,1586"
         },
         "on":[
            "https://iiif.europeana.eu/image/QNYVL2Z2FVHRGMK2UNXIP4DUUOTOVA2ND3WIPJQF6V23SO2CJ5UA/presentation_images/ee0edfa0-0220-11e6-a696-fa163e2dd531/node-3/image/BNL/Journal_historique_et_littéraire/1788/09/01/00007/full/full/0/default.jpg#xywh=276,813,31,27"
         ]
      }
   ]
}
```
#### Analysis
The AnnotationList for a canvas contains a resources element with references to text at all levels of text granularity.  This is indicated by a `dcType` element with values of `Word`, `Line`, `Block`, and `Page`.  All text contents are external.


### Text Contents
#### Examples

Example: https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57#char=0,1
```json
{
   "@context":"https://www.europeana.eu/schemas/context/edm.jsonld",
   "id":"https://www.europeana.eu/api/fulltext/9200396/BibliographicResource_3000118436165/efb162f0e4524fa766ae20e4f533af57",
   "type":"FullTextResource",
   "edmRights":"http://creativecommons.org/publicdomain/mark/1.0/",
   "language":"fr",
   "value":"i\nï, Septembre 1788.\n» rencontra, furent témoins de fes tranf-» ports & entendirent fes fermens. Mais le » comte de Murray étoit devenu l'objet n d’une haine fi générale , que perfonne ?» n’entreprit ni de calmer la rage du jennC si Hamilton, ni d’en prévenir l’elfet. Lé » 23 Janvier 1570, les députés d’Elifabetli « avoient reçu à Linlithgow une audience » de Murray, pour traiter de l’échange de «s Marie avec le duc de Northumbérland. s» Murray fe croyoit au moment d'un triom-31 phe complet. Il falloit pour fortir de la ville, pafl’er par une rue, au haut de la-« quelle étoit une galerie de bois, oit Ha-» milton l’attendoit. Il l’apperçut qui ve-m noit lentement à cheval ; le pafl’age étoit » refferré & rempli de peuple , il lui tira » un coup de moufquet qui l’étendit mort. 11 Hamilton ne fut point pourfuivi ; on lui 31 laiffa tout le tems de la retraite , & il n pafla aifément en France. Marie donna » des larmes à la mort de fon perfécuteur, « & demanda pour lui, à Dieu, miféricorde « & clémence. La douleur d’Elifabeth fut si différente ; elles’écrioit qu’elle avoir perdu « le meilleur ami qu'elle eût au monde, & » le plus dévoué à fes intérêts. Bien loin » de rendre la reine d’Ecofle au peuple qui si la redemandoit, Elifabeth envoya des »i troupes pour réprimer leur zele, & ce9 » troupes marquèrent leur route par une 11 défolation générale, en détruifant, par le n fer & par le feu, cinquante châteaux S? » trois cens villages. >1 Après l’infairfie dont le bâtard Murray s’eft couvert , il n’y en a pas qui égale celle qui a rendu Elifabeth odieufe & mé‘ A 4\n11"
}
```
#### Analysis
All resource URIs referenced in the AnnotationList return identical contents, regardless of `dcType` value specified in the annotation.  In order to identify the word-level or line-level portion of text referenced in each annotation, clients must parse the URI fragment of the textual resource, much as they would need to parse the fragment of a canvas garget to identify the rectangle of a canvas on which to display the text.






## Wellcome Library

Sample manifest: https://iiif.wellcomecollection.org/presentation/v2/b19956435
Presentation standard: 2

### References within manifest
Manifests link to text by using `seeAlso` elements in canvases pointing to METS ALTO XML URIs, *and also* `otherContent` elements pointing to annotations.

```json
{
   "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0002.jp2",
   "@type":"sc:Canvas",
   "label":"2",
   "thumbnail":{
      "@id":"https://iiif.wellcomecollection.org/thumbs/b19956435_0002.jp2/full/58,100/0/default.jpg",
      "@type":"dctypes:Image",
      "service":{
         "@context":"http://iiif.io/api/image/2/context.json",
         "@id":"https://iiif.wellcomecollection.org/thumbs/b19956435_0002.jp2",
         "profile":"http://iiif.io/api/image/2/level0.json",
         "protocol":"http://iiif.io/api/image",
         "width":597,
         "height":1024,
         "sizes":[
            {
               "width":58,
               "height":100
            },
            {
               "width":117,
               "height":200
            },
            {
               "width":233,
               "height":400
            },
            {
               "width":597,
               "height":1024
            }
         ]
      }
   },
   "seeAlso":{
      "@id":"https://api.wellcomecollection.org/text/alto/b19956435/b19956435_0002.jp2",
      "profile":"http://www.loc.gov/standards/alto/v3/alto.xsd",
      "format":"text/xml",
      "label":"METS-ALTO XML"
   },
   "height":2835,
   "width":1654,
   "images":[
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0002.jp2/painting/anno",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@id":"https://iiif.wellcomecollection.org/image/b19956435_0002.jp2/full/597,1024/0/default.jpg",
            "@type":"dctypes:Image",
            "format":"image/jpeg",
            "height":1024,
            "width":597,
            "service":{
               "@context":"http://iiif.io/api/image/2/context.json",
               "@id":"https://iiif.wellcomecollection.org/image/b19956435_0002.jp2",
               "profile":"http://iiif.io/api/image/2/level1.json",
               "protocol":"http://iiif.io/api/image",
               "width":1654,
               "height":2835
            }
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0002.jp2"
      }
   ],
   "otherContent":[
      {
         "@id":"https://iiif.wellcomecollection.org/annotations/v2/b19956435/b19956435_0002.jp2/line",
         "@type":"sc:AnnotationList",
         "label":"Text of page 2"
      }
   ],
   "within":""
},

```

#### Analysis
All canvases contain an `otherContent` element; pages with no OCR text return valid (but empty) documents.


### AnnotationList contents
#### Example
Example AnnotationList: https://iiif.wellcomecollection.org/annotations/v2/b19956435/b19956435_0007.jp2/line

```json
{
   "@context":"http://iiif.io/api/presentation/2/context.json",
   "@id":"https://iiif.wellcomecollection.org/annotations/v2/b19956435/b19956435_0007.jp2/line",
   "@type":"sc:AnnotationList",
   "resources":[
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2/supplementing/t0",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"cnt:ContentAsText",
            "format":"text/plain",
            "chars":"7"
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2#xywh=783,221,23,43"
      },
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2/supplementing/t1",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"cnt:ContentAsText",
            "format":"text/plain",
            "chars":"BATUS AND WASIIHOUSES."
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2#xywh=466,398,647,30"
      },
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2/supplementing/t2",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"cnt:ContentAsText",
            "format":"text/plain",
            "chars":"The Commissioners of Baths and Washhouses have"
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2#xywh=134,478,1380,53"
      },
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2/supplementing/t3",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"cnt:ContentAsText",
            "format":"text/plain",
            "chars":"furnished a statement of their Receipts and Expenditure,"
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2#xywh=72,543,1442,62"
      },
      {
         "@id":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2/supplementing/t4",
         "@type":"oa:Annotation",
         "motivation":"sc:painting",
         "resource":{
            "@type":"cnt:ContentAsText",
            "format":"text/plain",
            "chars":"and the same having been duly audited will be found"
         },
         "on":"https://iiif.wellcomecollection.org/presentation/b19956435/canvases/b19956435_0007.jp2#xywh=72,606,1444,64"
      },
...
```
#### Analysis
Each annotation appears to be at the line level of granularity, as specified in the URI.

### Text Contents
#### Examples

Example: 
```json

```
#### Analysis

### ALTO XML
Example: https://api.wellcomecollection.org/text/alto/b19956435/b19956435_0007.jp2
```xml
This XML file does not appear to have any style information associated with it. The document tree is shown below.
<alto xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://www.loc.gov/standards/alto/ns-v2#" xmlns:xlink="http://www.w3.org/1999/xlink" xsi:schemaLocation="http://www.loc.gov/standards/alto/ns-v2# http://www.loc.gov/standards/alto/alto-v2.0.xsd">
<Description>
<MeasurementUnit>mm10</MeasurementUnit>
<sourceImageInformation>
<fileName>b19956435_0007.tif</fileName>
</sourceImageInformation>
<OCRProcessing ID="OCRPROCESSING_1">
<preProcessingStep>
<processingSoftware>
<softwareCreator>Planman Technologies India Pvt. Ltd.</softwareCreator>
<softwareName>Book Flo</softwareName>
<softwareVersion>2.0</softwareVersion>
</processingSoftware>
</preProcessingStep>
<ocrProcessingStep>
<processingDateTime>2013-04-03T13:01:58</processingDateTime>
<processingAgency>Planman Technologies India Pvt. Ltd.</processingAgency>
<processingStepSettings>ABBYY Fine Reader Engine 10.0</processingStepSettings>
<processingSoftware>
<softwareCreator>ABBYY FineReader 10.0, Russia</softwareCreator>
<softwareName>FineReader 10.0</softwareName>
<softwareVersion>10.0</softwareVersion>
</processingSoftware>
</ocrProcessingStep>
</OCRProcessing>
</Description>
<Styles>
<TextStyle ID="TXT_33" FONTSIZE="13" FONTFAMILY="Times New Roman"/>
<TextStyle ID="TXT_34" FONTSIZE="8" FONTFAMILY="Times New Roman"/>
<ParagraphStyle ID="PAR_LEFT" ALIGN="Left"/>
<ParagraphStyle ID="PAR_BLOCK" ALIGN="Block"/>
<ParagraphStyle ID="PAR_RIGHT" ALIGN="Right"/>
<ParagraphStyle ID="PAR_CENTER" ALIGN="Center"/>
</Styles>
<Layout>
<Page ID="P7" HEIGHT="2406" WIDTH="1410" PHYSICAL_IMG_NR="7" PRINTED_IMG_NR="7" ACCURACY="99.57">
<TopMargin ID="P7_TM00001" HEIGHT="0" WIDTH="1410" HPOS="0" VPOS="0"/>
<LeftMargin ID="P7_LM00001" HEIGHT="2406" WIDTH="0" HPOS="0" VPOS="0"/>
<RightMargin ID="P7_RM00001" HEIGHT="2406" WIDTH="111" HPOS="2212" VPOS="0"/>
<BottomMargin ID="P7_BM00001" HEIGHT="193" WIDTH="1410" HPOS="0" VPOS="2212"/>
<PrintSpace ID="P7_PS00001" HEIGHT="2212" WIDTH="1298" HPOS="0" VPOS="0">
<TextBlock ID="P7_TB00001" HEIGHT="37" WIDTH="20" HPOS="668" VPOS="188" STYLEREFS="TXT_33 PAR_CENTER">
<TextLine ID="P7_TL00001" HEIGHT="37" WIDTH="20" HPOS="668" VPOS="188">
<String ID="P7_ST00001" CONTENT="7" HEIGHT="37" WIDTH="20" HPOS="668" VPOS="188" WC="1" CC="0"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00002" HEIGHT="26" WIDTH="552" HPOS="398" VPOS="338" STYLEREFS="TXT_34 PAR_LEFT">
<TextLine ID="P7_TL00002" HEIGHT="26" WIDTH="552" HPOS="398" VPOS="338">
<String ID="P7_ST00002" CONTENT="BATUS" HEIGHT="24" WIDTH="126" HPOS="398" VPOS="340" WC="0.82" CC="00080"/>
<SP ID="P7_SP00001" WIDTH="34" HPOS="525" VPOS="340"/>
<String ID="P7_ST00003" CONTENT="AND" HEIGHT="23" WIDTH="77" HPOS="561" VPOS="341" WC="1" CC="000"/>
<SP ID="P7_SP00002" WIDTH="34" HPOS="640" VPOS="340"/>
<String ID="P7_ST00004" CONTENT="WASIIHOUSES." HEIGHT="25" WIDTH="275" HPOS="675" VPOS="338" WC="0.93" CC="000000070000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00003" HEIGHT="206" WIDTH="1232" HPOS="61" VPOS="406" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00003" HEIGHT="45" WIDTH="1177" HPOS="115" VPOS="406">
<String ID="P7_ST00005" CONTENT="The" HEIGHT="38" WIDTH="81" HPOS="115" VPOS="414" WC="1" CC="000"/>
<SP ID="P7_SP00003" WIDTH="20" HPOS="198" VPOS="411"/>
<String ID="P7_ST00006" CONTENT="Commissioners" HEIGHT="41" WIDTH="319" HPOS="219" VPOS="410" WC="1" CC="0000000000000"/>
<SP ID="P7_SP00004" WIDTH="27" HPOS="539" VPOS="425"/>
<String ID="P7_ST00007" CONTENT="of" HEIGHT="38" WIDTH="45" HPOS="567" VPOS="410" WC="1" CC="00"/>
<SP ID="P7_SP00005" WIDTH="22" HPOS="613" VPOS="410"/>
<String ID="P7_ST00008" CONTENT="Baths" HEIGHT="38" WIDTH="127" HPOS="637" VPOS="409" WC="1" CC="00000"/>
<SP ID="P7_SP00006" WIDTH="27" HPOS="766" VPOS="423"/>
<String ID="P7_ST00009" CONTENT="and" HEIGHT="38" WIDTH="76" HPOS="794" VPOS="408" WC="0.76" CC="007"/>
<SP ID="P7_SP00007" WIDTH="27" HPOS="871" VPOS="408"/>
<String ID="P7_ST00010" CONTENT="Washhouses" HEIGHT="41" WIDTH="268" HPOS="900" VPOS="406" WC="0.87" CC="7000005000"/>
<SP ID="P7_SP00008" WIDTH="27" HPOS="1169" VPOS="408"/>
<String ID="P7_ST00011" CONTENT="have" HEIGHT="38" WIDTH="96" HPOS="1197" VPOS="408" WC="1" CC="0000"/>
</TextLine>
<TextLine ID="P7_TL00004" HEIGHT="53" WIDTH="1230" HPOS="62" VPOS="461">
<String ID="P7_ST00012" CONTENT="furnished" HEIGHT="40" WIDTH="197" HPOS="62" VPOS="465" WC="1" CC="000000000"/>
<SP ID="P7_SP00009" WIDTH="16" HPOS="260" VPOS="465"/>
<String ID="P7_ST00013" CONTENT="a" HEIGHT="25" WIDTH="23" HPOS="278" VPOS="479" WC="1" CC="0"/>
<SP ID="P7_SP00010" WIDTH="17" HPOS="303" VPOS="479"/>
<String ID="P7_ST00014" CONTENT="statement" HEIGHT="32" WIDTH="210" HPOS="321" VPOS="471" WC="1" CC="000000000"/>
<SP ID="P7_SP00011" WIDTH="11" HPOS="533" VPOS="471"/>
<String ID="P7_ST00015" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="546" VPOS="463" WC="1" CC="00"/>
<SP ID="P7_SP00012" WIDTH="12" HPOS="591" VPOS="463"/>
<String ID="P7_ST00016" CONTENT="their" HEIGHT="38" WIDTH="100" HPOS="605" VPOS="463" WC="1" CC="00000"/>
<SP ID="P7_SP00013" WIDTH="14" HPOS="706" VPOS="463"/>
<String ID="P7_ST00017" CONTENT="Receipts" HEIGHT="51" WIDTH="183" HPOS="722" VPOS="463" WC="1" CC="00000000"/>
<SP ID="P7_SP00014" WIDTH="13" HPOS="906" VPOS="477"/>
<String ID="P7_ST00018" CONTENT="and" HEIGHT="38" WIDTH="75" HPOS="921" VPOS="462" WC="1" CC="000"/>
<SP ID="P7_SP00015" WIDTH="11" HPOS="997" VPOS="461"/>
<String ID="P7_ST00019" CONTENT="Expenditure," HEIGHT="51" WIDTH="283" HPOS="1009" VPOS="461" WC="1" CC="000000000000"/>
</TextLine>
<TextLine ID="P7_TL00005" HEIGHT="55" WIDTH="1231" HPOS="62" VPOS="515">
<String ID="P7_ST00020" CONTENT="and" HEIGHT="38" WIDTH="73" HPOS="62" VPOS="521" WC="1" CC="000"/>
<SP ID="P7_SP00016" WIDTH="27" HPOS="137" VPOS="521"/>
<String ID="P7_ST00021" CONTENT="the" HEIGHT="38" WIDTH="65" HPOS="165" VPOS="520" WC="1" CC="000"/>
<SP ID="P7_SP00017" WIDTH="27" HPOS="231" VPOS="533"/>
<String ID="P7_ST00022" CONTENT="same" HEIGHT="24" WIDTH="104" HPOS="259" VPOS="533" WC="1" CC="0000"/>
<SP ID="P7_SP00018" WIDTH="27" HPOS="365" VPOS="519"/>
<String ID="P7_ST00023" CONTENT="having" HEIGHT="51" WIDTH="146" HPOS="393" VPOS="519" WC="1" CC="000000"/>
<SP ID="P7_SP00019" WIDTH="25" HPOS="541" VPOS="519"/>
<String ID="P7_ST00024" CONTENT="been" HEIGHT="38" WIDTH="97" HPOS="567" VPOS="519" WC="1" CC="0000"/>
<SP ID="P7_SP00020" WIDTH="28" HPOS="665" VPOS="518"/>
<String ID="P7_ST00025" CONTENT="duly" HEIGHT="50" WIDTH="95" HPOS="695" VPOS="517" WC="1" CC="0000"/>
<SP ID="P7_SP00021" WIDTH="27" HPOS="791" VPOS="530"/>
<String ID="P7_ST00026" CONTENT="audited" HEIGHT="38" WIDTH="158" HPOS="820" VPOS="515" WC="1" CC="0000000"/>
<SP ID="P7_SP00022" WIDTH="27" HPOS="979" VPOS="515"/>
<String ID="P7_ST00027" CONTENT="will" HEIGHT="38" WIDTH="79" HPOS="1008" VPOS="515" WC="1" CC="0000"/>
<SP ID="P7_SP00023" WIDTH="18" HPOS="1088" VPOS="516"/>
<String ID="P7_ST00028" CONTENT="be" HEIGHT="36" WIDTH="46" HPOS="1108" VPOS="517" WC="1" CC="00"/>
<SP ID="P7_SP00024" WIDTH="16" HPOS="1155" VPOS="515"/>
<String ID="P7_ST00029" CONTENT="found" HEIGHT="38" WIDTH="121" HPOS="1172" VPOS="515" WC="1" CC="00000"/>
</TextLine>
<TextLine ID="P7_TL00006" HEIGHT="39" WIDTH="185" HPOS="61" VPOS="573">
<String ID="P7_ST00030" CONTENT="annexed." HEIGHT="39" WIDTH="185" HPOS="61" VPOS="573" WC="1" CC="00000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00004" HEIGHT="27" WIDTH="348" HPOS="498" VPOS="663" STYLEREFS="TXT_34 PAR_LEFT">
<TextLine ID="P7_TL00007" HEIGHT="27" WIDTH="348" HPOS="498" VPOS="663">
<String ID="P7_ST00031" CONTENT="SUPPLY" HEIGHT="27" WIDTH="146" HPOS="498" VPOS="663" WC="1" CC="000000"/>
<SP ID="P7_SP00025" WIDTH="33" HPOS="646" VPOS="665"/>
<String ID="P7_ST00032" CONTENT="OF" HEIGHT="24" WIDTH="47" HPOS="679" VPOS="665" WC="1" CC="00"/>
<SP ID="P7_SP00026" WIDTH="35" HPOS="728" VPOS="664"/>
<String ID="P7_ST00033" CONTENT="GAS." HEIGHT="25" WIDTH="82" HPOS="764" VPOS="663" WC="0.85" CC="6000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00005" HEIGHT="375" WIDTH="1236" HPOS="60" VPOS="732" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00008" HEIGHT="53" WIDTH="1182" HPOS="111" VPOS="732">
<String ID="P7_ST00034" CONTENT="The" HEIGHT="39" WIDTH="84" HPOS="111" VPOS="733" WC="1" CC="000"/>
<SP ID="P7_SP00027" WIDTH="11" HPOS="197" VPOS="732"/>
<String ID="P7_ST00035" CONTENT="Vestry" HEIGHT="52" WIDTH="149" HPOS="209" VPOS="732" WC="1" CC="000000"/>
<SP ID="P7_SP00028" WIDTH="11" HPOS="358" VPOS="733"/>
<String ID="P7_ST00036" CONTENT="had" HEIGHT="38" WIDTH="73" HPOS="371" VPOS="732" WC="1" CC="000"/>
<SP ID="P7_SP00029" WIDTH="19" HPOS="446" VPOS="732"/>
<String ID="P7_ST00037" CONTENT="occasion" HEIGHT="38" WIDTH="174" HPOS="466" VPOS="733" WC="1" CC="00000000"/>
<SP ID="P7_SP00030" WIDTH="15" HPOS="641" VPOS="733"/>
<String ID="P7_ST00038" CONTENT="in" HEIGHT="38" WIDTH="38" HPOS="657" VPOS="733" WC="1" CC="00"/>
<SP ID="P7_SP00031" WIDTH="11" HPOS="697" VPOS="740"/>
<String ID="P7_ST00039" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="709" VPOS="733" WC="1" CC="000"/>
<SP ID="P7_SP00032" WIDTH="20" HPOS="777" VPOS="732"/>
<String ID="P7_ST00040" CONTENT="Second" HEIGHT="40" WIDTH="154" HPOS="798" VPOS="732" WC="1" CC="000000"/>
<SP ID="P7_SP00033" WIDTH="11" HPOS="953" VPOS="732"/>
<String ID="P7_ST00041" CONTENT="Annual" HEIGHT="38" WIDTH="161" HPOS="966" VPOS="732" WC="1" CC="000000"/>
<SP ID="P7_SP00034" WIDTH="13" HPOS="1128" VPOS="733"/>
<String ID="P7_ST00042" CONTENT="Report" HEIGHT="51" WIDTH="151" HPOS="1143" VPOS="734" WC="1" CC="000000"/>
</TextLine>
<TextLine ID="P7_TL00009" HEIGHT="53" WIDTH="1232" HPOS="60" VPOS="785">
<String ID="P7_ST00043" CONTENT="to" HEIGHT="32" WIDTH="38" HPOS="60" VPOS="794" WC="1" CC="00"/>
<SP ID="P7_SP00035" WIDTH="27" HPOS="100" VPOS="801"/>
<String ID="P7_ST00044" CONTENT="allude" HEIGHT="38" WIDTH="127" HPOS="128" VPOS="787" WC="1" CC="000000"/>
<SP ID="P7_SP00036" WIDTH="27" HPOS="257" VPOS="793"/>
<String ID="P7_ST00045" CONTENT="to" HEIGHT="32" WIDTH="38" HPOS="285" VPOS="793" WC="1" CC="00"/>
<SP ID="P7_SP00037" WIDTH="27" HPOS="325" VPOS="793"/>
<String ID="P7_ST00046" CONTENT="the" HEIGHT="38" WIDTH="65" HPOS="353" VPOS="786" WC="1" CC="000"/>
<SP ID="P7_SP00038" WIDTH="17" HPOS="419" VPOS="800"/>
<String ID="P7_ST00047" CONTENT="position" HEIGHT="51" WIDTH="168" HPOS="437" VPOS="787" WC="1" CC="00000000"/>
<SP ID="P7_SP00039" WIDTH="18" HPOS="607" VPOS="788"/>
<String ID="P7_ST00048" CONTENT="in" HEIGHT="36" WIDTH="38" HPOS="626" VPOS="788" WC="1" CC="00"/>
<SP ID="P7_SP00040" WIDTH="18" HPOS="666" VPOS="801"/>
<String ID="P7_ST00049" CONTENT="which" HEIGHT="38" WIDTH="127" HPOS="685" VPOS="786" WC="1" CC="00000"/>
<SP ID="P7_SP00041" WIDTH="19" HPOS="814" VPOS="786"/>
<String ID="P7_ST00050" CONTENT="the" HEIGHT="38" WIDTH="63" HPOS="834" VPOS="786" WC="1" CC="000"/>
<SP ID="P7_SP00042" WIDTH="16" HPOS="899" VPOS="785"/>
<String ID="P7_ST00051" CONTENT="Metropolis" HEIGHT="52" WIDTH="234" HPOS="916" VPOS="785" WC="1" CC="0000000000"/>
<SP ID="P7_SP00043" WIDTH="17" HPOS="1152" VPOS="801"/>
<String ID="P7_ST00052" CONTENT="stood," HEIGHT="45" WIDTH="122" HPOS="1170" VPOS="788" WC="1" CC="000000"/>
</TextLine>
<TextLine ID="P7_TL00010" HEIGHT="53" WIDTH="1234" HPOS="60" VPOS="839">
<String ID="P7_ST00053" CONTENT="by" HEIGHT="52" WIDTH="52" HPOS="60" VPOS="840" WC="1" CC="00"/>
<SP ID="P7_SP00044" WIDTH="18" HPOS="114" VPOS="855"/>
<String ID="P7_ST00054" CONTENT="reason" HEIGHT="24" WIDTH="135" HPOS="133" VPOS="855" WC="1" CC="000000"/>
<SP ID="P7_SP00045" WIDTH="27" HPOS="270" VPOS="855"/>
<String ID="P7_ST00055" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="298" VPOS="841" WC="1" CC="00"/>
<SP ID="P7_SP00046" WIDTH="20" HPOS="343" VPOS="841"/>
<String ID="P7_ST00056" CONTENT="a" HEIGHT="22" WIDTH="22" HPOS="364" VPOS="855" WC="1" CC="0"/>
<SP ID="P7_SP00047" WIDTH="27" HPOS="387" VPOS="854"/>
<String ID="P7_ST00057" CONTENT="combination" HEIGHT="38" WIDTH="261" HPOS="415" VPOS="840" WC="1" CC="00000000000"/>
<SP ID="P7_SP00048" WIDTH="27" HPOS="678" VPOS="855"/>
<String ID="P7_ST00058" CONTENT="011" HEIGHT="23" WIDTH="49" HPOS="706" VPOS="855" WC="0.85" CC="040"/>
<SP ID="P7_SP00049" WIDTH="28" HPOS="756" VPOS="847"/>
<String ID="P7_ST00059" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="786" VPOS="840" WC="1" CC="000"/>
<SP ID="P7_SP00050" WIDTH="26" HPOS="854" VPOS="855"/>
<String ID="P7_ST00060" CONTENT="part" HEIGHT="44" WIDTH="85" HPOS="881" VPOS="846" WC="1" CC="0000"/>
<SP ID="P7_SP00051" WIDTH="18" HPOS="967" VPOS="846"/>
<String ID="P7_ST00061" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="987" VPOS="839" WC="1" CC="00"/>
<SP ID="P7_SP00052" WIDTH="21" HPOS="1032" VPOS="839"/>
<String ID="P7_ST00062" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="1054" VPOS="840" WC="1" CC="000"/>
<SP ID="P7_SP00053" WIDTH="18" HPOS="1121" VPOS="855"/>
<String ID="P7_ST00063" CONTENT="various" HEIGHT="38" WIDTH="154" HPOS="1141" VPOS="841" WC="1" CC="0000000"/>
</TextLine>
<TextLine ID="P7_TL00011" HEIGHT="52" WIDTH="1232" HPOS="63" VPOS="894">
<String ID="P7_ST00064" CONTENT="Companies" HEIGHT="52" WIDTH="232" HPOS="63" VPOS="894" WC="1" CC="000000000"/>
<SP ID="P7_SP00054" WIDTH="17" HPOS="297" VPOS="909"/>
<String ID="P7_ST00065" CONTENT="authorized" HEIGHT="38" WIDTH="224" HPOS="315" VPOS="894" WC="0.91" CC="0000044000"/>
<SP ID="P7_SP00055" WIDTH="17" HPOS="541" VPOS="894"/>
<String ID="P7_ST00066" CONTENT="by" HEIGHT="49" WIDTH="53" HPOS="559" VPOS="894" WC="1" CC="00"/>
<SP ID="P7_SP00056" WIDTH="14" HPOS="613" VPOS="894"/>
<String ID="P7_ST00067" CONTENT="Act" HEIGHT="38" WIDTH="80" HPOS="629" VPOS="894" WC="1" CC="000"/>
<SP ID="P7_SP00057" WIDTH="17" HPOS="710" VPOS="900"/>
<String ID="P7_ST00068" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="728" VPOS="894" WC="1" CC="00"/>
<SP ID="P7_SP00058" WIDTH="14" HPOS="774" VPOS="894"/>
<String ID="P7_ST00069" CONTENT="Parliament" HEIGHT="38" WIDTH="240" HPOS="789" VPOS="894" WC="1" CC="0000000000"/>
<SP ID="P7_SP00059" WIDTH="17" HPOS="1031" VPOS="900"/>
<String ID="P7_ST00070" CONTENT="to" HEIGHT="31" WIDTH="39" HPOS="1049" VPOS="900" WC="1" CC="00"/>
<SP ID="P7_SP00060" WIDTH="16" HPOS="1090" VPOS="894"/>
<String ID="P7_ST00071" CONTENT="light" HEIGHT="51" WIDTH="100" HPOS="1108" VPOS="894" WC="1" CC="00000"/>
<SP ID="P7_SP00061" WIDTH="16" HPOS="1209" VPOS="900"/>
<String ID="P7_ST00072" CONTENT="the" HEIGHT="38" WIDTH="68" HPOS="1227" VPOS="894" WC="1" CC="000"/>
</TextLine>
<TextLine ID="P7_TL00012" HEIGHT="52" WIDTH="1235" HPOS="61" VPOS="947">
<String ID="P7_ST00073" CONTENT="Metropolis" HEIGHT="52" WIDTH="227" HPOS="61" VPOS="947" WC="1" CC="0000000000"/>
<SP ID="P7_SP00062" WIDTH="25" HPOS="290" VPOS="963"/>
<String ID="P7_ST00074" CONTENT="with" HEIGHT="38" WIDTH="93" HPOS="316" VPOS="948" WC="1" CC="0000"/>
<SP ID="P7_SP00063" WIDTH="30" HPOS="411" VPOS="947"/>
<String ID="P7_ST00075" CONTENT="Gas," HEIGHT="51" WIDTH="95" HPOS="442" VPOS="947" WC="1" CC="0000"/>
<SP ID="P7_SP00064" WIDTH="19" HPOS="539" VPOS="955"/>
<String ID="P7_ST00076" CONTENT="to" HEIGHT="32" WIDTH="38" HPOS="559" VPOS="955" WC="1" CC="00"/>
<SP ID="P7_SP00065" WIDTH="23" HPOS="599" VPOS="961"/>
<String ID="P7_ST00077" CONTENT="restrict" HEIGHT="38" WIDTH="153" HPOS="623" VPOS="948" WC="1" CC="00000000"/>
<SP ID="P7_SP00066" WIDTH="18" HPOS="778" VPOS="954"/>
<String ID="P7_ST00078" CONTENT="the" HEIGHT="38" WIDTH="65" HPOS="797" VPOS="947" WC="1" CC="000"/>
<SP ID="P7_SP00067" WIDTH="19" HPOS="863" VPOS="961"/>
<String ID="P7_ST00079" CONTENT="supply" HEIGHT="52" WIDTH="142" HPOS="883" VPOS="947" WC="1" CC="000000"/>
<SP ID="P7_SP00068" WIDTH="17" HPOS="1027" VPOS="948"/>
<String ID="P7_ST00080" CONTENT="by" HEIGHT="51" WIDTH="53" HPOS="1045" VPOS="948" WC="1" CC="00"/>
<SP ID="P7_SP00069" WIDTH="19" HPOS="1099" VPOS="948"/>
<String ID="P7_ST00081" CONTENT="dividing" HEIGHT="52" WIDTH="176" HPOS="1120" VPOS="947" WC="1" CC="00000000"/>
</TextLine>
<TextLine ID="P7_TL00013" HEIGHT="53" WIDTH="1233" HPOS="61" VPOS="1000">
<String ID="P7_ST00082" CONTENT="the" HEIGHT="38" WIDTH="63" HPOS="61" VPOS="1001" WC="1" CC="000"/>
<SP ID="P7_SP00070" WIDTH="45" HPOS="126" VPOS="1001"/>
<String ID="P7_ST00083" CONTENT="Metropolis" HEIGHT="51" WIDTH="233" HPOS="172" VPOS="1001" WC="1" CC="0000000000"/>
<SP ID="P7_SP00071" WIDTH="49" HPOS="407" VPOS="1001"/>
<String ID="P7_ST00084" CONTENT="into" HEIGHT="38" WIDTH="82" HPOS="458" VPOS="1001" WC="1" CC="0000"/>
<SP ID="P7_SP00072" WIDTH="48" HPOS="541" VPOS="1002"/>
<String ID="P7_ST00085" CONTENT="districts," HEIGHT="48" WIDTH="184" HPOS="590" VPOS="1002" WC="1" CC="0000000000"/>
<SP ID="P7_SP00073" WIDTH="50" HPOS="776" VPOS="1016"/>
<String ID="P7_ST00086" CONTENT="and" HEIGHT="38" WIDTH="77" HPOS="828" VPOS="1000" WC="1" CC="000"/>
<SP ID="P7_SP00074" WIDTH="48" HPOS="906" VPOS="1000"/>
<String ID="P7_ST00087" CONTENT="confining" HEIGHT="53" WIDTH="200" HPOS="955" VPOS="1000" WC="1" CC="000000000"/>
<SP ID="P7_SP00075" WIDTH="44" HPOS="1157" VPOS="1016"/>
<String ID="P7_ST00088" CONTENT="each" HEIGHT="38" WIDTH="92" HPOS="1203" VPOS="1002" WC="1" CC="0000"/>
</TextLine>
<TextLine ID="P7_TL00014" HEIGHT="53" WIDTH="546" HPOS="64" VPOS="1054">
<String ID="P7_ST00089" CONTENT="Company" HEIGHT="53" WIDTH="206" HPOS="64" VPOS="1054" WC="1" CC="0000000"/>
<SP ID="P7_SP00076" WIDTH="19" HPOS="271" VPOS="1062"/>
<String ID="P7_ST00090" CONTENT="to" HEIGHT="32" WIDTH="39" HPOS="292" VPOS="1062" WC="1" CC="00"/>
<SP ID="P7_SP00077" WIDTH="18" HPOS="332" VPOS="1070"/>
<String ID="P7_ST00091" CONTENT="one" HEIGHT="25" WIDTH="73" HPOS="352" VPOS="1069" WC="1" CC="000"/>
<SP ID="P7_SP00078" WIDTH="17" HPOS="426" VPOS="1054"/>
<String ID="P7_ST00092" CONTENT="district." HEIGHT="39" WIDTH="165" HPOS="445" VPOS="1054" WC="1" CC="000000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00006" HEIGHT="267" WIDTH="1236" HPOS="61" VPOS="1107" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00015" HEIGHT="53" WIDTH="1182" HPOS="113" VPOS="1107">
<String ID="P7_ST00093" CONTENT="At" HEIGHT="40" WIDTH="59" HPOS="113" VPOS="1107" WC="1" CC="00"/>
<SP ID="P7_SP00079" WIDTH="17" HPOS="173" VPOS="1115"/>
<String ID="P7_ST00094" CONTENT="the" HEIGHT="38" WIDTH="67" HPOS="192" VPOS="1109" WC="1" CC="000"/>
<SP ID="P7_SP00080" WIDTH="18" HPOS="260" VPOS="1109"/>
<String ID="P7_ST00095" CONTENT="date" HEIGHT="38" WIDTH="89" HPOS="280" VPOS="1109" WC="1" CC="0000"/>
<SP ID="P7_SP00081" WIDTH="18" HPOS="370" VPOS="1123"/>
<String ID="P7_ST00096" CONTENT="of" HEIGHT="38" WIDTH="43" HPOS="390" VPOS="1109" WC="1" CC="00"/>
<SP ID="P7_SP00082" WIDTH="22" HPOS="434" VPOS="1109"/>
<String ID="P7_ST00097" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="457" VPOS="1109" WC="1" CC="000"/>
<SP ID="P7_SP00083" WIDTH="19" HPOS="524" VPOS="1109"/>
<String ID="P7_ST00098" CONTENT="Second" HEIGHT="40" WIDTH="153" HPOS="545" VPOS="1109" WC="1" CC="000000"/>
<SP ID="P7_SP00084" WIDTH="17" HPOS="699" VPOS="1108"/>
<String ID="P7_ST00099" CONTENT="Annual" HEIGHT="38" WIDTH="161" HPOS="717" VPOS="1108" WC="1" CC="000000"/>
<SP ID="P7_SP00085" WIDTH="19" HPOS="880" VPOS="1108"/>
<String ID="P7_ST00100" CONTENT="Report," HEIGHT="52" WIDTH="161" HPOS="900" VPOS="1108" WC="1" CC="0000000"/>
<SP ID="P7_SP00086" WIDTH="20" HPOS="1063" VPOS="1115"/>
<String ID="P7_ST00101" CONTENT="the" HEIGHT="39" WIDTH="66" HPOS="1084" VPOS="1108" WC="1" CC="000"/>
<SP ID="P7_SP00087" WIDTH="20" HPOS="1151" VPOS="1122"/>
<String ID="P7_ST00102" CONTENT="whole" HEIGHT="39" WIDTH="123" HPOS="1172" VPOS="1108" WC="1" CC="00000"/>
</TextLine>
<TextLine ID="P7_TL00016" HEIGHT="52" WIDTH="1234" HPOS="62" VPOS="1161">
<String ID="P7_ST00103" CONTENT="subject" HEIGHT="50" WIDTH="152" HPOS="62" VPOS="1163" WC="1" CC="0000000"/>
<SP ID="P7_SP00088" WIDTH="16" HPOS="215" VPOS="1168"/>
<String ID="P7_ST00104" CONTENT="was" HEIGHT="23" WIDTH="78" HPOS="233" VPOS="1177" WC="1" CC="000"/>
<SP ID="P7_SP00089" WIDTH="18" HPOS="313" VPOS="1177"/>
<String ID="P7_ST00105" CONTENT="under" HEIGHT="38" WIDTH="125" HPOS="332" VPOS="1162" WC="1" CC="00000"/>
<SP ID="P7_SP00090" WIDTH="21" HPOS="458" VPOS="1169"/>
<String ID="P7_ST00106" CONTENT="the" HEIGHT="37" WIDTH="66" HPOS="480" VPOS="1164" WC="1" CC="000"/>
<SP ID="P7_SP00091" WIDTH="24" HPOS="547" VPOS="1177"/>
<String ID="P7_ST00107" CONTENT="consideration" HEIGHT="40" WIDTH="280" HPOS="573" VPOS="1162" WC="0.96" CC="0000004000000"/>
<SP ID="P7_SP00092" WIDTH="24" HPOS="854" VPOS="1176"/>
<String ID="P7_ST00108" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="879" VPOS="1161" WC="1" CC="00"/>
<SP ID="P7_SP00093" WIDTH="14" HPOS="925" VPOS="1161"/>
<String ID="P7_ST00109" CONTENT="a" HEIGHT="23" WIDTH="22" HPOS="940" VPOS="1176" WC="1" CC="0"/>
<SP ID="P7_SP00094" WIDTH="21" HPOS="963" VPOS="1161"/>
<String ID="P7_ST00110" CONTENT="Parliamentary" HEIGHT="52" WIDTH="311" HPOS="985" VPOS="1161" WC="1" CC="0000000000000"/>
</TextLine>
<TextLine ID="P7_TL00017" HEIGHT="40" WIDTH="1234" HPOS="63" VPOS="1215">
<String ID="P7_ST00111" CONTENT="Committee." HEIGHT="39" WIDTH="244" HPOS="63" VPOS="1215" WC="1" CC="0000000000"/>
<SP ID="P7_SP00095" WIDTH="55" HPOS="309" VPOS="1215"/>
<String ID="P7_ST00112" CONTENT="That" HEIGHT="38" WIDTH="105" HPOS="365" VPOS="1215" WC="1" CC="0000"/>
<SP ID="P7_SP00096" WIDTH="19" HPOS="472" VPOS="1215"/>
<String ID="P7_ST00113" CONTENT="Committee" HEIGHT="40" WIDTH="238" HPOS="492" VPOS="1215" WC="1" CC="000000000"/>
<SP ID="P7_SP00097" WIDTH="19" HPOS="732" VPOS="1215"/>
<String ID="P7_ST00114" CONTENT="has" HEIGHT="38" WIDTH="66" HPOS="752" VPOS="1215" WC="1" CC="000"/>
<SP ID="P7_SP00098" WIDTH="19" HPOS="820" VPOS="1215"/>
<String ID="P7_ST00115" CONTENT="held" HEIGHT="38" WIDTH="89" HPOS="840" VPOS="1215" WC="1" CC="0000"/>
<SP ID="P7_SP00099" WIDTH="18" HPOS="931" VPOS="1215"/>
<String ID="P7_ST00116" CONTENT="numerous" HEIGHT="24" WIDTH="206" HPOS="950" VPOS="1230" WC="1" CC="00000000"/>
<SP ID="P7_SP00100" WIDTH="18" HPOS="1158" VPOS="1230"/>
<String ID="P7_ST00117" CONTENT="meet" HEIGHT="27" WIDTH="120" HPOS="1177" VPOS="1226" WC="1" CC="00000" SUBS_TYPE="HypPart1" SUBS_CONTENT="meetings,"/>
<HYP CONTENT="-" WIDTH="16" HPOS="1281" VPOS="1240"/>
</TextLine>
<TextLine ID="P7_TL00018" HEIGHT="52" WIDTH="1233" HPOS="61" VPOS="1269">
<String ID="P7_ST00118" CONTENT="ings," HEIGHT="52" WIDTH="98" HPOS="61" VPOS="1269" WC="1" CC="00000" SUBS_TYPE="HypPart2" SUBS_CONTENT="meetings,"/>
<SP ID="P7_SP00101" WIDTH="19" HPOS="160" VPOS="1284"/>
<String ID="P7_ST00119" CONTENT="and" HEIGHT="37" WIDTH="77" HPOS="181" VPOS="1270" WC="1" CC="000"/>
<SP ID="P7_SP00102" WIDTH="27" HPOS="259" VPOS="1270"/>
<String ID="P7_ST00120" CONTENT="several" HEIGHT="39" WIDTH="144" HPOS="287" VPOS="1270" WC="1" CC="0000000"/>
<SP ID="P7_SP00103" WIDTH="26" HPOS="432" VPOS="1270"/>
<String ID="P7_ST00121" CONTENT="witnesses" HEIGHT="39" WIDTH="200" HPOS="459" VPOS="1270" WC="1" CC="000000000"/>
<SP ID="P7_SP00104" WIDTH="26" HPOS="661" VPOS="1270"/>
<String ID="P7_ST00122" CONTENT="have" HEIGHT="38" WIDTH="96" HPOS="688" VPOS="1270" WC="1" CC="0000"/>
<SP ID="P7_SP00105" WIDTH="27" HPOS="785" VPOS="1270"/>
<String ID="P7_ST00123" CONTENT="been" HEIGHT="38" WIDTH="100" HPOS="814" VPOS="1270" WC="1" CC="0000"/>
<SP ID="P7_SP00106" WIDTH="27" HPOS="916" VPOS="1282"/>
<String ID="P7_ST00124" CONTENT="examined," HEIGHT="49" WIDTH="217" HPOS="944" VPOS="1269" WC="1" CC="000000000"/>
<SP ID="P7_SP00107" WIDTH="33" HPOS="1162" VPOS="1269"/>
<String ID="P7_ST00125" CONTENT="from" HEIGHT="39" WIDTH="99" HPOS="1196" VPOS="1269" WC="1" CC="0000"/>
</TextLine>
<TextLine ID="P7_TL00019" HEIGHT="52" WIDTH="1187" HPOS="62" VPOS="1322">
<String ID="P7_ST00126" CONTENT="whom" HEIGHT="38" WIDTH="130" HPOS="62" VPOS="1323" WC="1" CC="0000"/>
<SP ID="P7_SP00108" WIDTH="16" HPOS="193" VPOS="1336"/>
<String ID="P7_ST00127" CONTENT="much" HEIGHT="38" WIDTH="115" HPOS="211" VPOS="1323" WC="1" CC="0000"/>
<SP ID="P7_SP00109" WIDTH="19" HPOS="327" VPOS="1323"/>
<String ID="P7_ST00128" CONTENT="important" HEIGHT="51" WIDTH="211" HPOS="347" VPOS="1323" WC="1" CC="000000000"/>
<SP ID="P7_SP00110" WIDTH="18" HPOS="560" VPOS="1325"/>
<String ID="P7_ST00129" CONTENT="information" HEIGHT="39" WIDTH="249" HPOS="579" VPOS="1322" WC="1" CC="00000000000"/>
<SP ID="P7_SP00111" WIDTH="17" HPOS="830" VPOS="1322"/>
<String ID="P7_ST00130" CONTENT="has" HEIGHT="38" WIDTH="67" HPOS="849" VPOS="1322" WC="1" CC="000"/>
<SP ID="P7_SP00112" WIDTH="16" HPOS="917" VPOS="1324"/>
<String ID="P7_ST00131" CONTENT="been" HEIGHT="37" WIDTH="99" HPOS="935" VPOS="1324" WC="1" CC="0000"/>
<SP ID="P7_SP00113" WIDTH="17" HPOS="1035" VPOS="1336"/>
<String ID="P7_ST00132" CONTENT="obtained." HEIGHT="38" WIDTH="195" HPOS="1054" VPOS="1323" WC="1" CC="000000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00007" HEIGHT="266" WIDTH="1235" HPOS="63" VPOS="1375" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00020" HEIGHT="52" WIDTH="1181" HPOS="116" VPOS="1375">
<String ID="P7_ST00133" CONTENT="It" HEIGHT="38" WIDTH="38" HPOS="116" VPOS="1376" WC="1" CC="00"/>
<SP ID="P7_SP00114" WIDTH="30" HPOS="155" VPOS="1376"/>
<String ID="P7_ST00134" CONTENT="has" HEIGHT="38" WIDTH="69" HPOS="187" VPOS="1376" WC="1" CC="000"/>
<SP ID="P7_SP00115" WIDTH="32" HPOS="257" VPOS="1390"/>
<String ID="P7_ST00135" CONTENT="since" HEIGHT="38" WIDTH="104" HPOS="290" VPOS="1376" WC="1" CC="00000"/>
<SP ID="P7_SP00116" WIDTH="31" HPOS="395" VPOS="1378"/>
<String ID="P7_ST00136" CONTENT="been" HEIGHT="37" WIDTH="98" HPOS="427" VPOS="1378" WC="1" CC="0000"/>
<SP ID="P7_SP00117" WIDTH="31" HPOS="526" VPOS="1377"/>
<String ID="P7_ST00137" CONTENT="deemed" HEIGHT="39" WIDTH="161" HPOS="558" VPOS="1376" WC="1" CC="000000"/>
<SP ID="P7_SP00118" WIDTH="32" HPOS="721" VPOS="1376"/>
<String ID="P7_ST00138" CONTENT="necessary" HEIGHT="38" WIDTH="202" HPOS="754" VPOS="1390" WC="1" CC="000000000"/>
<SP ID="P7_SP00119" WIDTH="26" HPOS="957" VPOS="1382"/>
<String ID="P7_ST00139" CONTENT="to" HEIGHT="32" WIDTH="41" HPOS="984" VPOS="1382" WC="1" CC="00"/>
<SP ID="P7_SP00120" WIDTH="25" HPOS="1027" VPOS="1375"/>
<String ID="P7_ST00140" CONTENT="introduce" HEIGHT="32" WIDTH="202" HPOS="1053" VPOS="1383" WC="1" CC="000000000"/>
<SP ID="P7_SP00121" WIDTH="18" HPOS="1256" VPOS="1391"/>
<String ID="P7_ST00141" CONTENT="a" HEIGHT="22" WIDTH="22" HPOS="1275" VPOS="1391" WC="1" CC="0"/>
</TextLine>
<TextLine ID="P7_TL00021" HEIGHT="52" WIDTH="1235" HPOS="63" VPOS="1429">
<String ID="P7_ST00142" CONTENT="Bill" HEIGHT="38" WIDTH="79" HPOS="63" VPOS="1429" WC="1" CC="0000"/>
<SP ID="P7_SP00122" WIDTH="17" HPOS="143" VPOS="1430"/>
<String ID="P7_ST00143" CONTENT="into" HEIGHT="38" WIDTH="82" HPOS="162" VPOS="1430" WC="1" CC="0000"/>
<SP ID="P7_SP00123" WIDTH="19" HPOS="246" VPOS="1429"/>
<String ID="P7_ST00144" CONTENT="Parliament" HEIGHT="40" WIDTH="239" HPOS="266" VPOS="1429" WC="1" CC="0000000000"/>
<SP ID="P7_SP00124" WIDTH="17" HPOS="507" VPOS="1437"/>
<String ID="P7_ST00145" CONTENT="with" HEIGHT="38" WIDTH="93" HPOS="525" VPOS="1430" WC="1" CC="0000"/>
<SP ID="P7_SP00125" WIDTH="18" HPOS="620" VPOS="1430"/>
<String ID="P7_ST00146" CONTENT="a" HEIGHT="23" WIDTH="22" HPOS="640" VPOS="1445" WC="1" CC="0"/>
<SP ID="P7_SP00126" WIDTH="17" HPOS="663" VPOS="1445"/>
<String ID="P7_ST00147" CONTENT="view" HEIGHT="38" WIDTH="98" HPOS="682" VPOS="1430" WC="1" CC="0000"/>
<SP ID="P7_SP00127" WIDTH="14" HPOS="781" VPOS="1436"/>
<String ID="P7_ST00148" CONTENT="to" HEIGHT="31" WIDTH="38" HPOS="796" VPOS="1436" WC="1" CC="00"/>
<SP ID="P7_SP00128" WIDTH="17" HPOS="836" VPOS="1443"/>
<String ID="P7_ST00149" CONTENT="regulate" HEIGHT="52" WIDTH="176" HPOS="855" VPOS="1429" WC="1" CC="00000000"/>
<SP ID="P7_SP00129" WIDTH="17" HPOS="1032" VPOS="1443"/>
<String ID="P7_ST00150" CONTENT="and" HEIGHT="38" WIDTH="77" HPOS="1050" VPOS="1429" WC="1" CC="000"/>
<SP ID="P7_SP00130" WIDTH="17" HPOS="1128" VPOS="1429"/>
<String ID="P7_ST00151" CONTENT="control" HEIGHT="38" WIDTH="151" HPOS="1147" VPOS="1430" WC="1" CC="0000000"/>
</TextLine>
<TextLine ID="P7_TL00022" HEIGHT="53" WIDTH="1233" HPOS="64" VPOS="1482">
<String ID="P7_ST00152" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="64" VPOS="1483" WC="1" CC="000"/>
<SP ID="P7_SP00131" WIDTH="27" HPOS="131" VPOS="1483"/>
<String ID="P7_ST00153" CONTENT="future" HEIGHT="39" WIDTH="132" HPOS="159" VPOS="1483" WC="1" CC="000000"/>
<SP ID="P7_SP00132" WIDTH="29" HPOS="292" VPOS="1498"/>
<String ID="P7_ST00154" CONTENT="supply," HEIGHT="51" WIDTH="154" HPOS="322" VPOS="1484" WC="1" CC="0000000"/>
<SP ID="P7_SP00133" WIDTH="29" HPOS="477" VPOS="1498"/>
<String ID="P7_ST00155" CONTENT="subject" HEIGHT="50" WIDTH="152" HPOS="508" VPOS="1485" WC="1" CC="0000000"/>
<SP ID="P7_SP00134" WIDTH="36" HPOS="661" VPOS="1490"/>
<String ID="P7_ST00156" CONTENT="to" HEIGHT="30" WIDTH="39" HPOS="698" VPOS="1491" WC="1" CC="00"/>
<SP ID="P7_SP00135" WIDTH="31" HPOS="739" VPOS="1496"/>
<String ID="P7_ST00157" CONTENT="such" HEIGHT="39" WIDTH="95" HPOS="771" VPOS="1482" WC="1" CC="0000"/>
<SP ID="P7_SP00136" WIDTH="29" HPOS="867" VPOS="1482"/>
<String ID="P7_ST00158" CONTENT="provisions" HEIGHT="51" WIDTH="214" HPOS="898" VPOS="1482" WC="1" CC="0000000000"/>
<SP ID="P7_SP00137" WIDTH="30" HPOS="1113" VPOS="1497"/>
<String ID="P7_ST00159" CONTENT="as" HEIGHT="23" WIDTH="41" HPOS="1144" VPOS="1497" WC="1" CC="00"/>
<SP ID="P7_SP00138" WIDTH="32" HPOS="1187" VPOS="1498"/>
<String ID="P7_ST00160" CONTENT="will" HEIGHT="38" WIDTH="77" HPOS="1220" VPOS="1483" WC="1" CC="0000"/>
</TextLine>
<TextLine ID="P7_TL00023" HEIGHT="53" WIDTH="1232" HPOS="64" VPOS="1535">
<String ID="P7_ST00161" CONTENT="protect" HEIGHT="44" WIDTH="152" HPOS="64" VPOS="1542" WC="1" CC="0000000"/>
<SP ID="P7_SP00139" WIDTH="32" HPOS="217" VPOS="1543"/>
<String ID="P7_ST00162" CONTENT="the" HEIGHT="38" WIDTH="67" HPOS="250" VPOS="1536" WC="1" CC="000"/>
<SP ID="P7_SP00140" WIDTH="35" HPOS="319" VPOS="1551"/>
<String ID="P7_ST00163" CONTENT="rate-payers" HEIGHT="44" WIDTH="243" HPOS="355" VPOS="1545" WC="1" CC="00000000000"/>
<SP ID="P7_SP00141" WIDTH="35" HPOS="600" VPOS="1551"/>
<String ID="P7_ST00164" CONTENT="without" HEIGHT="38" WIDTH="165" HPOS="636" VPOS="1536" WC="1" CC="0000000"/>
<SP ID="P7_SP00142" WIDTH="34" HPOS="803" VPOS="1535"/>
<String ID="P7_ST00165" CONTENT="interfering" HEIGHT="52" WIDTH="231" HPOS="839" VPOS="1535" WC="1" CC="00000000000"/>
<SP ID="P7_SP00143" WIDTH="30" HPOS="1071" VPOS="1551"/>
<String ID="P7_ST00166" CONTENT="with" HEIGHT="38" WIDTH="96" HPOS="1102" VPOS="1536" WC="1" CC="0000"/>
<SP ID="P7_SP00144" WIDTH="30" HPOS="1199" VPOS="1537"/>
<String ID="P7_ST00167" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="1231" VPOS="1537" WC="1" CC="000"/>
</TextLine>
<TextLine ID="P7_TL00024" HEIGHT="54" WIDTH="861" HPOS="66" VPOS="1588">
<String ID="P7_ST00168" CONTENT="equitable" HEIGHT="52" WIDTH="198" HPOS="66" VPOS="1588" WC="1" CC="000000000"/>
<SP ID="P7_SP00145" WIDTH="18" HPOS="265" VPOS="1605"/>
<String ID="P7_ST00169" CONTENT="rights" HEIGHT="52" WIDTH="127" HPOS="284" VPOS="1590" WC="1" CC="000000"/>
<SP ID="P7_SP00146" WIDTH="17" HPOS="412" VPOS="1605"/>
<String ID="P7_ST00170" CONTENT="of" HEIGHT="38" WIDTH="44" HPOS="430" VPOS="1591" WC="1" CC="00"/>
<SP ID="P7_SP00147" WIDTH="11" HPOS="476" VPOS="1591"/>
<String ID="P7_ST00171" CONTENT="the" HEIGHT="38" WIDTH="67" HPOS="488" VPOS="1591" WC="1" CC="000"/>
<SP ID="P7_SP00148" WIDTH="19" HPOS="557" VPOS="1590"/>
<String ID="P7_ST00172" CONTENT="Gas" HEIGHT="40" WIDTH="82" HPOS="577" VPOS="1590" WC="1" CC="000"/>
<SP ID="P7_SP00149" WIDTH="20" HPOS="660" VPOS="1590"/>
<String ID="P7_ST00173" CONTENT="Companies." HEIGHT="51" WIDTH="245" HPOS="681" VPOS="1590" WC="1" CC="0000000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00008" HEIGHT="105" WIDTH="1231" HPOS="66" VPOS="1642" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00025" HEIGHT="53" WIDTH="1181" HPOS="116" VPOS="1642">
<String ID="P7_ST00174" CONTENT="The" HEIGHT="38" WIDTH="84" HPOS="116" VPOS="1643" WC="1" CC="000"/>
<SP ID="P7_SP00150" WIDTH="18" HPOS="202" VPOS="1644"/>
<String ID="P7_ST00175" CONTENT="Delegates" HEIGHT="52" WIDTH="210" HPOS="221" VPOS="1643" WC="1" CC="000000000"/>
<SP ID="P7_SP00151" WIDTH="17" HPOS="433" VPOS="1657"/>
<String ID="P7_ST00176" CONTENT="appointed" HEIGHT="51" WIDTH="211" HPOS="452" VPOS="1644" WC="1" CC="000000000"/>
<SP ID="P7_SP00152" WIDTH="22" HPOS="664" VPOS="1644"/>
<String ID="P7_ST00177" CONTENT="by" HEIGHT="50" WIDTH="53" HPOS="688" VPOS="1645" WC="1" CC="00"/>
<SP ID="P7_SP00153" WIDTH="18" HPOS="742" VPOS="1650"/>
<String ID="P7_ST00178" CONTENT="this" HEIGHT="38" WIDTH="76" HPOS="762" VPOS="1643" WC="1" CC="0000"/>
<SP ID="P7_SP00154" WIDTH="17" HPOS="839" VPOS="1642"/>
<String ID="P7_ST00179" CONTENT="Parish" HEIGHT="38" WIDTH="138" HPOS="857" VPOS="1642" WC="1" CC="000000"/>
<SP ID="P7_SP00155" WIDTH="17" HPOS="996" VPOS="1643"/>
<String ID="P7_ST00180" CONTENT="are" HEIGHT="24" WIDTH="64" HPOS="1015" VPOS="1656" WC="1" CC="000"/>
<SP ID="P7_SP00156" WIDTH="19" HPOS="1080" VPOS="1656"/>
<String ID="P7_ST00181" CONTENT="watching" HEIGHT="51" WIDTH="197" HPOS="1100" VPOS="1642" WC="1" CC="00000000"/>
</TextLine>
<TextLine ID="P7_TL00026" HEIGHT="51" WIDTH="530" HPOS="66" VPOS="1696">
<String ID="P7_ST00182" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="66" VPOS="1696" WC="1" CC="000"/>
<SP ID="P7_SP00157" WIDTH="19" HPOS="133" VPOS="1711"/>
<String ID="P7_ST00183" CONTENT="progress" HEIGHT="37" WIDTH="179" HPOS="154" VPOS="1711" WC="1" CC="00000000"/>
<SP ID="P7_SP00158" WIDTH="13" HPOS="334" VPOS="1711"/>
<String ID="P7_ST00184" CONTENT="of" HEIGHT="38" WIDTH="45" HPOS="348" VPOS="1698" WC="1" CC="00"/>
<SP ID="P7_SP00159" WIDTH="11" HPOS="395" VPOS="1698"/>
<String ID="P7_ST00185" CONTENT="this" HEIGHT="38" WIDTH="78" HPOS="408" VPOS="1697" WC="1" CC="0000"/>
<SP ID="P7_SP00160" WIDTH="18" HPOS="487" VPOS="1698"/>
<String ID="P7_ST00186" CONTENT="Bill." HEIGHT="38" WIDTH="88" HPOS="507" VPOS="1697" WC="1" CC="00000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00009" HEIGHT="265" WIDTH="1231" HPOS="66" VPOS="1748" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00027" HEIGHT="54" WIDTH="1180" HPOS="117" VPOS="1748">
<String ID="P7_ST00187" CONTENT="There" HEIGHT="38" WIDTH="127" HPOS="117" VPOS="1750" WC="1" CC="00000"/>
<SP ID="P7_SP00161" WIDTH="27" HPOS="246" VPOS="1750"/>
<String ID="P7_ST00188" CONTENT="is" HEIGHT="38" WIDTH="31" HPOS="274" VPOS="1750" WC="1" CC="00"/>
<SP ID="P7_SP00162" WIDTH="27" HPOS="306" VPOS="1765"/>
<String ID="P7_ST00189" CONTENT="every" HEIGHT="38" WIDTH="117" HPOS="335" VPOS="1764" WC="1" CC="00000"/>
<SP ID="P7_SP00163" WIDTH="27" HPOS="453" VPOS="1765"/>
<String ID="P7_ST00190" CONTENT="reasonable" HEIGHT="38" WIDTH="223" HPOS="481" VPOS="1750" WC="1" CC="0000000000"/>
<SP ID="P7_SP00164" WIDTH="13" HPOS="706" VPOS="1764"/>
<String ID="P7_ST00191" CONTENT="prospect" HEIGHT="45" WIDTH="181" HPOS="720" VPOS="1755" WC="1" CC="00000000"/>
<SP ID="P7_SP00165" WIDTH="18" HPOS="902" VPOS="1755"/>
<String ID="P7_ST00192" CONTENT="that" HEIGHT="38" WIDTH="85" HPOS="922" VPOS="1750" WC="1" CC="0000"/>
<SP ID="P7_SP00166" WIDTH="19" HPOS="1008" VPOS="1748"/>
<String ID="P7_ST00193" CONTENT="Government" HEIGHT="40" WIDTH="269" HPOS="1028" VPOS="1748" WC="1" CC="0000000000"/>
</TextLine>
<TextLine ID="P7_TL00028" HEIGHT="53" WIDTH="1231" HPOS="66" VPOS="1801">
<String ID="P7_ST00194" CONTENT="will" HEIGHT="38" WIDTH="79" HPOS="66" VPOS="1802" WC="1" CC="0000"/>
<SP ID="P7_SP00167" WIDTH="17" HPOS="147" VPOS="1802"/>
<String ID="P7_ST00195" CONTENT="render" HEIGHT="37" WIDTH="135" HPOS="165" VPOS="1804" WC="1" CC="000000"/>
<SP ID="P7_SP00168" WIDTH="17" HPOS="302" VPOS="1804"/>
<String ID="P7_ST00196" CONTENT="its" HEIGHT="37" WIDTH="50" HPOS="320" VPOS="1804" WC="1" CC="000"/>
<SP ID="P7_SP00169" WIDTH="27" HPOS="372" VPOS="1817"/>
<String ID="P7_ST00197" CONTENT="assistance" HEIGHT="38" WIDTH="211" HPOS="400" VPOS="1804" WC="1" CC="0000000000"/>
<SP ID="P7_SP00170" WIDTH="17" HPOS="612" VPOS="1805"/>
<String ID="P7_ST00198" CONTENT="in" HEIGHT="36" WIDTH="39" HPOS="631" VPOS="1805" WC="1" CC="00"/>
<SP ID="P7_SP00171" WIDTH="18" HPOS="672" VPOS="1817"/>
<String ID="P7_ST00199" CONTENT="passing" HEIGHT="51" WIDTH="156" HPOS="691" VPOS="1803" WC="1" CC="0000000"/>
<SP ID="P7_SP00172" WIDTH="16" HPOS="849" VPOS="1809"/>
<String ID="P7_ST00200" CONTENT="through" HEIGHT="49" WIDTH="171" HPOS="866" VPOS="1802" WC="1" CC="0000000"/>
<SP ID="P7_SP00173" WIDTH="20" HPOS="1038" VPOS="1801"/>
<String ID="P7_ST00201" CONTENT="Parliament" HEIGHT="38" WIDTH="237" HPOS="1060" VPOS="1801" WC="1" CC="0000000000"/>
</TextLine>
<TextLine ID="P7_TL00029" HEIGHT="54" WIDTH="1229" HPOS="67" VPOS="1854">
<String ID="P7_ST00202" CONTENT="such" HEIGHT="38" WIDTH="92" HPOS="67" VPOS="1855" WC="1" CC="0000"/>
<SP ID="P7_SP00174" WIDTH="25" HPOS="160" VPOS="1855"/>
<String ID="P7_ST00203" CONTENT="a" HEIGHT="22" WIDTH="22" HPOS="187" VPOS="1871" WC="1" CC="0"/>
<SP ID="P7_SP00175" WIDTH="27" HPOS="210" VPOS="1855"/>
<String ID="P7_ST00204" CONTENT="Bill" HEIGHT="38" WIDTH="79" HPOS="238" VPOS="1855" WC="1" CC="0000"/>
<SP ID="P7_SP00176" WIDTH="26" HPOS="319" VPOS="1856"/>
<String ID="P7_ST00205" CONTENT="as" HEIGHT="23" WIDTH="40" HPOS="346" VPOS="1871" WC="1" CC="00"/>
<SP ID="P7_SP00177" WIDTH="21" HPOS="387" VPOS="1871"/>
<String ID="P7_ST00206" CONTENT="will" HEIGHT="38" WIDTH="80" HPOS="409" VPOS="1857" WC="1" CC="0000"/>
<SP ID="P7_SP00178" WIDTH="18" HPOS="491" VPOS="1857"/>
<String ID="P7_ST00207" CONTENT="meet" HEIGHT="31" WIDTH="103" HPOS="510" VPOS="1864" WC="1" CC="0000"/>
<SP ID="P7_SP00179" WIDTH="17" HPOS="614" VPOS="1864"/>
<String ID="P7_ST00208" CONTENT="the" HEIGHT="37" WIDTH="65" HPOS="633" VPOS="1857" WC="1" CC="000"/>
<SP ID="P7_SP00180" WIDTH="17" HPOS="699" VPOS="1871"/>
<String ID="P7_ST00209" CONTENT="exigencies" HEIGHT="52" WIDTH="220" HPOS="717" VPOS="1855" WC="1" CC="0000000000"/>
<SP ID="P7_SP00181" WIDTH="17" HPOS="939" VPOS="1869"/>
<String ID="P7_ST00210" CONTENT="of" HEIGHT="38" WIDTH="43" HPOS="958" VPOS="1855" WC="1" CC="00"/>
<SP ID="P7_SP00182" WIDTH="12" HPOS="1002" VPOS="1855"/>
<String ID="P7_ST00211" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="1016" VPOS="1855" WC="1" CC="000"/>
<SP ID="P7_SP00183" WIDTH="18" HPOS="1083" VPOS="1869"/>
<String ID="P7_ST00212" CONTENT="case," HEIGHT="34" WIDTH="96" HPOS="1103" VPOS="1869" WC="1" CC="00000"/>
<SP ID="P7_SP00184" WIDTH="20" HPOS="1200" VPOS="1869"/>
<String ID="P7_ST00213" CONTENT="and" HEIGHT="38" WIDTH="75" HPOS="1221" VPOS="1854" WC="1" CC="000"/>
</TextLine>
<TextLine ID="P7_TL00030" HEIGHT="54" WIDTH="1229" HPOS="67" VPOS="1907">
<String ID="P7_ST00214" CONTENT="that" HEIGHT="38" WIDTH="85" HPOS="67" VPOS="1908" WC="1" CC="0000"/>
<SP ID="P7_SP00185" WIDTH="16" HPOS="154" VPOS="1909"/>
<String ID="P7_ST00215" CONTENT="in" HEIGHT="37" WIDTH="40" HPOS="171" VPOS="1909" WC="1" CC="00"/>
<SP ID="P7_SP00186" WIDTH="16" HPOS="213" VPOS="1916"/>
<String ID="P7_ST00216" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="231" VPOS="1910" WC="1" CC="000"/>
<SP ID="P7_SP00187" WIDTH="18" HPOS="298" VPOS="1923"/>
<String ID="P7_ST00217" CONTENT="course" HEIGHT="24" WIDTH="134" HPOS="318" VPOS="1923" WC="1" CC="000000"/>
<SP ID="P7_SP00188" WIDTH="17" HPOS="453" VPOS="1924"/>
<String ID="P7_ST00218" CONTENT="of" HEIGHT="37" WIDTH="44" HPOS="472" VPOS="1910" WC="1" CC="00"/>
<SP ID="P7_SP00189" WIDTH="12" HPOS="517" VPOS="1910"/>
<String ID="P7_ST00219" CONTENT="the" HEIGHT="37" WIDTH="66" HPOS="530" VPOS="1910" WC="1" CC="000"/>
<SP ID="P7_SP00190" WIDTH="17" HPOS="597" VPOS="1924"/>
<String ID="P7_ST00220" CONTENT="present" HEIGHT="45" WIDTH="154" HPOS="616" VPOS="1916" WC="1" CC="0000000"/>
<SP ID="P7_SP00191" WIDTH="19" HPOS="771" VPOS="1909"/>
<String ID="P7_ST00221" CONTENT="Session" HEIGHT="39" WIDTH="154" HPOS="791" VPOS="1909" WC="1" CC="0000000"/>
<SP ID="P7_SP00192" WIDTH="17" HPOS="947" VPOS="1909"/>
<String ID="P7_ST00222" CONTENT="it" HEIGHT="38" WIDTH="30" HPOS="966" VPOS="1909" WC="1" CC="00"/>
<SP ID="P7_SP00193" WIDTH="18" HPOS="997" VPOS="1916"/>
<String ID="P7_ST00223" CONTENT="will" HEIGHT="39" WIDTH="77" HPOS="1016" VPOS="1908" WC="1" CC="0000"/>
<SP ID="P7_SP00194" WIDTH="17" HPOS="1095" VPOS="1908"/>
<String ID="P7_ST00224" CONTENT="pass" HEIGHT="38" WIDTH="87" HPOS="1114" VPOS="1921" WC="1" CC="0000"/>
<SP ID="P7_SP00195" WIDTH="17" HPOS="1202" VPOS="1921"/>
<String ID="P7_ST00225" CONTENT="and" HEIGHT="38" WIDTH="76" HPOS="1220" VPOS="1907" WC="1" CC="000"/>
</TextLine>
<TextLine ID="P7_TL00031" HEIGHT="51" WIDTH="885" HPOS="68" VPOS="1961">
<String ID="P7_ST00226" CONTENT="relieve" HEIGHT="38" WIDTH="138" HPOS="68" VPOS="1961" WC="1" CC="0000000"/>
<SP ID="P7_SP00196" WIDTH="18" HPOS="207" VPOS="1969"/>
<String ID="P7_ST00227" CONTENT="the" HEIGHT="38" WIDTH="66" HPOS="226" VPOS="1962" WC="1" CC="000"/>
<SP ID="P7_SP00197" WIDTH="18" HPOS="293" VPOS="1962"/>
<String ID="P7_ST00228" CONTENT="Parishes" HEIGHT="38" WIDTH="181" HPOS="313" VPOS="1962" WC="1" CC="00000000"/>
<SP ID="P7_SP00198" WIDTH="18" HPOS="495" VPOS="1963"/>
<String ID="P7_ST00229" CONTENT="from" HEIGHT="38" WIDTH="98" HPOS="514" VPOS="1963" WC="1" CC="0000"/>
<SP ID="P7_SP00199" WIDTH="17" HPOS="613" VPOS="1963"/>
<String ID="P7_ST00230" CONTENT="future" HEIGHT="37" WIDTH="129" HPOS="632" VPOS="1963" WC="1" CC="000000"/>
<SP ID="P7_SP00200" WIDTH="17" HPOS="762" VPOS="1976"/>
<String ID="P7_ST00231" CONTENT="anxiety." HEIGHT="50" WIDTH="172" HPOS="781" VPOS="1962" WC="1" CC="00000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00010" HEIGHT="27" WIDTH="728" HPOS="312" VPOS="2090" STYLEREFS="TXT_34 PAR_LEFT">
<TextLine ID="P7_TL00032" HEIGHT="27" WIDTH="728" HPOS="312" VPOS="2090">
<String ID="P7_ST00232" CONTENT="METROPOLITAN" HEIGHT="25" WIDTH="304" HPOS="312" VPOS="2092" WC="1" CC="000000000000"/>
<SP ID="P7_SP00201" WIDTH="34" HPOS="618" VPOS="2092"/>
<String ID="P7_ST00233" CONTENT="BOARD" HEIGHT="23" WIDTH="127" HPOS="653" VPOS="2092" WC="1" CC="00000"/>
<SP ID="P7_SP00202" WIDTH="34" HPOS="782" VPOS="2092"/>
<String ID="P7_ST00234" CONTENT="OF" HEIGHT="22" WIDTH="46" HPOS="817" VPOS="2092" WC="1" CC="00"/>
<SP ID="P7_SP00203" WIDTH="32" HPOS="865" VPOS="2090"/>
<String ID="P7_ST00235" CONTENT="WORKS." HEIGHT="25" WIDTH="143" HPOS="898" VPOS="2090" WC="1" CC="000000"/>
</TextLine>
</TextBlock>
<TextBlock ID="P7_TB00011" HEIGHT="58" WIDTH="1167" HPOS="126" VPOS="2153" STYLEREFS="TXT_33 PAR_BLOCK">
<TextLine ID="P7_TL00033" HEIGHT="58" WIDTH="1167" HPOS="126" VPOS="2153">
<String ID="P7_ST00236" CONTENT="William" HEIGHT="40" WIDTH="170" HPOS="126" VPOS="2158" WC="1" CC="0000000"/>
<SP ID="P7_SP00204" WIDTH="14" HPOS="297" VPOS="2159"/>
<String ID="P7_ST00237" CONTENT="Henry" HEIGHT="52" WIDTH="138" HPOS="312" VPOS="2159" WC="1" CC="00000"/>
<SP ID="P7_SP00205" WIDTH="11" HPOS="452" VPOS="2160"/>
<String ID="P7_ST00238" CONTENT="Dalton," HEIGHT="48" WIDTH="159" HPOS="463" VPOS="2160" WC="1" CC="0000000"/>
<SP ID="P7_SP00206" WIDTH="10" HPOS="623" VPOS="2159"/>
<String ID="P7_ST00239" CONTENT="Esq.," HEIGHT="51" WIDTH="109" HPOS="635" VPOS="2159" WC="1" CC="00000"/>
<SP ID="P7_SP00207" WIDTH="19" HPOS="745" VPOS="2173"/>
<String ID="P7_ST00240" CONTENT="elected" HEIGHT="39" WIDTH="145" HPOS="765" VPOS="2158" WC="1" CC="0000000"/>
<SP ID="P7_SP00208" WIDTH="13" HPOS="911" VPOS="2158"/>
<String ID="P7_ST00241" CONTENT="by" HEIGHT="48" WIDTH="52" HPOS="926" VPOS="2159" WC="1" CC="00"/>
<SP ID="P7_SP00209" WIDTH="15" HPOS="979" VPOS="2162"/>
<String ID="P7_ST00242" CONTENT="this" HEIGHT="38" WIDTH="74" HPOS="995" VPOS="2155" WC="1" CC="0000"/>
<SP ID="P7_SP00210" WIDTH="11" HPOS="1071" VPOS="2153"/>
<String ID="P7_ST00243" CONTENT="Vestry" HEIGHT="50" WIDTH="150" HPOS="1083" VPOS="2153" WC="1" CC="000000"/>
<SP ID="P7_SP00211" WIDTH="19" HPOS="1235" VPOS="2158"/>
<String ID="P7_ST00244" CONTENT="to" HEIGHT="32" WIDTH="38" HPOS="1255" VPOS="2158" WC="1" CC="00"/>
</TextLine>
</TextBlock>
</PrintSpace>
</Page>
</Layout>
</alto>
```

## Provider

Sample manifest: https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/manifest
Presentation standard: 2

### References within manifest
Manifests link to text by using annotations referenced by `otherContent` elements

```json
```

#### Analysis
All canvases contain an `otherContent` element; some links return 404 codes (presumably for canvases containing no text).



### AnnotationList contents
#### Example
Example AnnotationList: 

```json
```
#### Analysis


### Text Contents
#### Examples

Example: 
```json

```
#### Analysis




## Provider

Sample manifest: https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/manifest
Presentation standard: 2

### References within manifest
Manifests link to text by using annotations referenced by `otherContent` elements

```json
```

#### Analysis
All canvases contain an `otherContent` element; some links return 404 codes (presumably for canvases containing no text).



### AnnotationList contents
#### Example
Example AnnotationList: 

```json
```
#### Analysis


### Text Contents
#### Examples

Example: 
```json

```
#### Analysis



## Provider

Sample manifest: https://iiif.europeana.eu/presentation/9200396/BibliographicResource_3000118436165/manifest
Presentation standard: 2

### References within manifest
Manifests link to text by using annotations referenced by `otherContent` elements

```json
```

#### Analysis
All canvases contain an `otherContent` element; some links return 404 codes (presumably for canvases containing no text).



### AnnotationList contents
#### Example
Example AnnotationList: 

```json
```
#### Analysis


### Text Contents
#### Examples

Example: 
```json

```
#### Analysis


