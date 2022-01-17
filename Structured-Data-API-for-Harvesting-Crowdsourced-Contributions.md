# Structured Data API for Harvesting Crowdsourced Contributions (Draft)

The following API supports harvesting crowdsourced contributions of structured data from FromThePage for integration with library, archive, museum and publishing systems.  

## Background

Although crowdsourcing efforts in cultural heritage have proven successful, integrating crowd contributions back into institutional systems--archival finding aids, library catalog systems, museum collection management database, or digital edition publishing platforms--remains a challenge.  With the support of the IIIF Consortium, a [IIIF-based API](https://github.com/benwbrum/fromthepage/wiki/FromThePage-Support-for-the-IIIF-Presentation-API-and-Web-Annotations) was developed in 2016/2017 to support harvesting free-form transcription and translation data from FromThePage.  However, this API is of limited use for institutions running field-based, spreadsheet-based, or metadata creation projects, since transcripts must be scraped for the structured data rendered within them.

In our experience, institutions using FromThePage's existing spreadsheet-based exports need the following:
* What the user-entered data is
* What kind of object the data represents (an individual page vs. metadata for an entire work)
* Which fields in the user-entered data correspond with which fields in their institutional systems
* Who created the data
* Any contextual information about the data's reliability, like user-created notes or items flagged for review

Exposing this data helps institutions evaluate quality and make the data usable, even after it has been exported.

## Structured Data Endpoint Response



## Structured Data Endpoint Reference
References to the structured data response are embedded within 



