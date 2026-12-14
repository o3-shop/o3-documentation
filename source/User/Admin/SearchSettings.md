# Search settings

Two settings for the storefront search came with 1.7. Both are in the admin under *Master Settings*, *Core Settings*, tab *Settings*, group *Search*.

## Search relevance

*Rank search results by relevance (field order of the search fields) on the first result page, unless a sorting is selected.*

If it is on, the first page of a new search lists the products that match in the first search field before those that match in a later field. The fields and their order are set under *Fields to be considered in Search* in the same group. It does not apply when a visitor chooses a sorting, and not on later pages.

It is off by default. Leave it off if a module replaces the search and brings its own sorting, for example an extended search module. The setting is stored as `blSearchRelevanceSort`.

## Search suggestions

*Enable Search Suggest Dropdown* shows suggestions in a dropdown while a visitor types in the search field. *Number of entries in Search Suggest Dropdown* sets how many entries it shows at most.
