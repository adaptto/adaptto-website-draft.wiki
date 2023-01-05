Brainstorming modeling adaptTo() content for Helix

Overarching topics

* How to model the different yearly editions of adaptTo() websites? they all share the same site codebase, but have different content, slightly different navigation structures etc. within google drive, each yearly edition website should be maintained separately.
* How to model the "speaker database"? for each speaker, name, photo, bio and some metadata is maintained to be reused across the yearly edition websites?

Content modeling within the website

* Main navigation modeled as document as in boilerplate (with exception of the list of all yearly editions, this should be generated automatically or included from a central place)
* Footer navigation - same as main navigation, but in a separate document
* Homepage:
  * The "sidebar" column with organizer, sponsors, follow use should be maintained in a separate document as it is included on every page. It should be possible to switch this off on individual pages per metadata.
  * The bottom teasers "Why attend", "Why become a sponsor": same as the sidebar, separate document, possible to switch off for individual pages
  * Hero teaser (image and "Save the date"): should be a dedicated block
  * Rest of the page: default content
* Other content pages: same as homepage, without the hero teaser block
* Gallery ([example](https://adapt.to/2021/en/conference/gallery.html)): Gallery can contain lots of images. It's inconvenient to maintain them all within a document. Ideally, the document contains a block with a link to a separate folder, and the gallery renders all images in that folder in file name order. This would be very convenient for the business users.
* program committee ([example](https://adapt.to/2021/en/conference/program-committee.html)): probably using cards block
* some special pages with 3rdparty integrations: [newsletter](https://adapt.to/2021/en/conference/newsletter.html), [google maps](https://adapt.to/2019/en/venue.html), ticket shop
* talk detail page ([example](https://adapt.to/2021/en/schedule/aem-cloud-service-from-a-developer-perspective.html)): outline is default content, the other parts should be probably metadata:
  * talk duration
  * video ref, presentation ref and more refs
  * speaker reference (reference to "speaker database")
  * tags
* speaker detail page ([example](https://adapt.to/2021/en/conference/speaker.detail.suffix.html/carsten-ziegeler.html)): automatically generated from data in "speaker database", each speaker has a document with bio as default content and some metadata like company, twitter link.
  * we need the possibility to maintain different instances of this document for speakers over the years, as their employment etc. may change, and we do not want to show the old relation for the previous yearly editions
  * the links to the talks from current/other years need to be generated automatically based on the references in the talk detail pages
* speaker overview page ([example](https://adapt.to/2021/en/conference/speaker.html)): to be generated automatically based on a distinct list of all speakers references in talk detail pages, with data from "speaker database"
* schedule page ([example](https://adapt.to/2021/en/schedule.html)): to be generated automatically from all talk detail pages.
  * unsure where to place the order/day association. within AEM, we did not store this in the talk detail pages, but in the schedule page, allowing the editor to move the talks around there on a single page, only the duration is used from the talk detail pages. it would be convenient to model this somehow this way in helix as well. probably just a table with a row per day and links to the talks in a cell. we need special markup for the additional lines in the schedule not related to talks like breaks, and special slots like opening words.
* part of the website are presentations (PDF files) uploaded after the talks. ideally, they are just uploaded as PDF to google drive, and linked in the metadata of the talk detail pages.