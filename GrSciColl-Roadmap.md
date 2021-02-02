# Roadmap for GrSciColl

First, here is a list of relevant documents and links to keep in mind:
* [GrSciColl on GBIF](https://www.gbif.org/grscicoll)
* [Part of the work program 2021 relating to the Catalogue collections](https://docs.gbif-uat.org/2021-work-programme/en/#activity-2c-catalogue-collections-2)
* [GrSciColl-related open GitHub issues](https://github.com/gbif/registry/issues?q=is%3Aopen+is%3Aissue+label%3AGRSciColl)
* [Collection API](https://www.gbif.org/developer/registry#collections)
* https://discourse.gbif.org/t/integrated-summary-from-17-to-30-april-2020/2166

## Data Model and Content

Here we are talking about the what goes in GrSciColl and how it is structured.
The situation at the moment is the following:
* The original model was inherited along with the content from GrBio.
* Some fields and machine Tags were added to accommodate for the integration of iDigBio and Index Herbarium data:
  * Explanation of the IH mapping: https://github.com/gbif/registry/issues/167
  * Explanation of the iDigBio mapping/integration: https://github.com/gbif/registry/issues/169 and https://github.com/gbif/registry/issues/187
* The fields available for institutions, collections and staff can be found here: https://github.com/gbif/gbif-api/tree/master/src/main/java/org/gbif/api/model/collections
* The data content is quite messy. It contains many duplicates (see https://github.com/gbif/registry/issues/189) as well as institutions that should be collections (https://github.com/gbif/registry/issues/259).

### To do:
* Document the types of identifiers supported.
* Document Collection Catalogue (https://github.com/gbif/registry/issues/254) and fields.
* Clean up as many duplicates and erroneous entries as possible.
* Explore adding DOIs to entries.
* More long-term: ask the community for input to rethink/improve the data model, see the WP 2021 item:
  > Pilot a profile of the TDWG Collection Descriptions to capture collection-level metadata; include taxa, geography, time and quantity dimensions as a minimum.

## Data Editing

Here we are talking about the workflow/guidelines as well as the channels and tools available to edit GrSciColl content.
* A lot of the records are updated/added during our monthly(?) synchronisation with IH.
* Almost all the other updates are made via the registry console (https://registry.gbif.org).
* Only a handful of editors have been granted permissions to edit GrSciColl data (and all of them were given and introduction to the console first).
* GrSciColl editors and users have different have different scopes in the API (see https://github.com/gbif/registry/issues/179) however, this is not yet reflected in the registry console
* Non-editors must sent their requests to editors or the GBIF Secretariat by (to scientific-collections@gbif.org or helpdesk@gbif.org) or by clicking on the "suggest a change" button on the GrSciColl pages (which then sends an email to the secretariat).
* The collection API and registry console have functions allowing editors to merge/link duplicates and transform institutions into collections (see related issues https://github.com/gbif/registry/issues/255 and https://github.com/gbif/registry/issues/259).
* Currently, we have no established guidelines for GrSciColl editing. The only document available is a little summary guide for GrSciColl editors.

### To do:
* Implement permission scopes in the console.
* Implement a system to create/fill collection information from EML files (dataset metadata).
* Work on improving interface/email template/... to help non-editors make edit suggestions. NB: we might have to wait for item below before making a fully functional interface.

From WP 2021:
* > Document clear guidelines for data managers to avoid unnecessary record duplication, with a focus on decisions affecting citation and linking data.
* > Establish a global editorial team formed by key stakeholders and authorities (including Index Herbariorum, iDigBio, ALA, NCBI Biocollections, DiSSCo, CETAF and GGBN) to agree on future data curation workflows, responsibilities, mandate and issue resolution mechanisms, and to guide development requirements
* > Explore synchronization of content with the Consortium of European Taxonomic Facilities (CETAF) Registry (under development)

## Data Use

Here we are talking about what GrSciColl (= registry + Collection API) can be/is used for.
* The Lookup service is used to link occurrence specimens on GBIF to institutions and collections. It is documented [here](https://github.com/gbif/registry/blob/dev/registry-service/README.md)
* IDigBio is also using the registry and collection API for their system: https://www.idigbio.org/portal/collections (how this was arranged: https://github.com/gbif/registry/issues/229)



.... to finish