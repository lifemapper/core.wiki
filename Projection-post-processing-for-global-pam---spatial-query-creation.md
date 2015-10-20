# Suggestion
==============

Add an optional post-processing step on projection computation to create the PAV for the Global PAM as well as create spatial index for the archive browser

# Benefits
==========
1. We won't need a separate job for the intersection
2. The Solr index would be updated on projection completion, so it will be more up-to-date
3. PAV available when projection is available

# Questions to answer
=====================
* Which projections will we create PAVs for?
  - All?
  - Current scenario only?
* What should the intersection parameters be?
  - Static?
  - Use the input data to determine?

# Workflow
==========
* A job is requested from the job server
  * If it meets the criteria, a post processing step is specified to create a PAV and spatial index information
* Projection is computed
* If post processing step is present
  * Intersect the projection against the Global PAM shapegrid
    * Use parameters specified in the job request
  * Process the intersected projection (PAV) and create WKT entries for the present cells
  * Add the PAV and WKT files to the projection package
* POST the results of the projection computation to the job server
* The job server writes the projection information
* The job server creates a document to be added to the archive Solr instance
* If a WKT file is present, add spatial information to the index document
* The index document is posted to the Solr index
* If a PAV file is present, write it to the file system and do whatever else we decide for Global PAM