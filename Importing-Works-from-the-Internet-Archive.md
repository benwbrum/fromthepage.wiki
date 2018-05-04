*FromThePage supports transcribing books hosted on the Internet Archive.  This is a great way to explore documents that have already been digitized, and it's actually easier to set up than uploading scans directly to FromThePage.*

<h2>Option 1: URL-based Imports</h2>

1. Log in as a user who is authorized to own works.
1. Click the Dashboard link (located next to the login link)
1. On the left side of the screen, you'll see an area called "Owner Actions".
1. Click on "Import a Book from the Internet Archive"
1. Cut-and-paste the URL of the Internet Archive page for the book you want to import, then press "next"
1. See the section "Import an Internet Archive Book" below

<h2>Option 2: Navigate the Internet Archive through FromThePage</h2>
<h3>Find your institution's collection in Archive.org's OAI repository.</h3>

1. Log in as a user who is authorized to own works.
1. Click the Dashboard link (located next to the login link)
1. On the left side of the screen, you'll see an area called "Owner Actions".
1. Click Explore OAI Repositories
1. Click "Show All Sets" next to the Archive.org link  *Wait a very long time (possibly several minutes) for FromThePage to query Archive.org for all its OAI sets. This is a very long list indeed.*
1. Search the page for your institution.  
1. Click "Save for future use" next to the spec.
1. This should redirect you to the dashboard again.  There should now be a link in the owner's section saying "List works to import from *your collection*".  

<h3>Find your work in the Archive.org collection.</h3>

1. Click the "List works to import" link.  This will query Archive.org for the works it has in that OAI set. 
1. Click the Import button beside one of the field notes.  


<h2>Import the Internet Archive Book</h2>
Clicking "Import" on either of the above options will imports all the relevant Archive.org information about the book, as well as information for each scanned leaf into FromThePage.  This process may take a couple of minutes, depending on how many leaves are in the scan.  The import process adds this IA book to the user's staging area (accessible via the dashboard), and redirects straight to the Manage Import screen.

<h3>Review and convert the Archive.org book</h3>
The Manage Import screen shows all the pages imported from Archive.org and provides the following three features:

* Purge Delete Scans: Some leaves that Archive.org scans are classified as of type="Delete".  These are apparently things like color calibration cards and such, and are never displayed by Archive.org.  These should be purged, so press this button.

* Retitle from OCR: this is unique to pre-printed 20th-century daybooks.  For these materials, the OCR has done a pretty good job of parsing the date that's printed at the top of each page.  I've written code to re-title the numeric page numbers (which are really leaf titles) based on these parsed OCR entries.  Press this button and wait a few minutes for the parsing to happen.  The pages will be re-titled from OCR, and while they may need correction, it can save a lot of effort for diaries and journals.

* Convert to FromThePage: This converts an Archive.org-imported book and its leaves into a FromThePage work with corresponding pages.  This is the final piece of the IA book importer.  It also may take a few minutes to run, so please be patient.

Once the converter is finished, you can access the work from the dashboard.  Move on to [[Preparing a Work for Transcription]].