
# Notes

IA:

* files are in items
* item for a single book
* items can be in collections
* collections can be in collections

formats:

1. start as PDF (bitmaps) - TBD, how large?
2. switched to JPGs for flipping pages online
    * available at varying scales
3. OCR'd text converted to e.g. epub, fallible. quality will vary from book to book



----

* Intended user experience of an IA Universal Library channel
  * High level architecture
  * Structure (flat)
  * Number of items (70k)
  * File sizes
  * Studio vs Kolibri
  * Metadata (author, description, title, license, keywords...)
  * File format(s)
* Technical architecture
* Next steps


----

Node:
* call and page through a query
* persist so it doesn't have to be run each time

---

Option 1:

* parameters to kick off script (sort, quantity, collection ID)
* make query to IA API (either local command line or HTTP)
* get subset of metadata back, serialize it to disk.
  * Note: do we have to retrieve descriptions separately?
  * Descriptions might need to be converted to plain text. Might need to truncate
* read in and process using sushi chef into channel data structures - decide on topics here
* for each item/resource:
  * make query to IA API to retrieve per-item metadata which specifies the files and formats (e.g. get the epub)
  * select which of the available file(s) we actually want
    * within pipeline, enforce size constraints
    * make sure we don't move stuff around on a scale that doesn't work
    * parameterize script to enforce size limits, sort by e.g. popularity, search query, etc.
  * download selected files [sushi chef]
  * use sushi chef to associate files with content resources in the channel
  * upload file to _studio_

Option 2:

Already specify YAML file which maps to offline directory structure: 1 dir per item, with metadata _and_ binary files contained

e.g. (collection, detail level, quantity) => directory structure with metadata and files


---

where does the IA API live?

* http direct to main IA site
* intermediary offline API living on IA servers
* intermediary offline API living on sushi chef server


----

next steps

* [DEVON] stub out what's needed by sushi chef data structures
* [MITRA] look at what options above are most appropriate to generate/retrieve those structures

----

Idea: lazy-load files as-needed

