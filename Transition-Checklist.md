## Prior to beginning

1. Direct all people with write access to the old CMS to cease making changes.

## Data Import

Total estimated time to complete: 5 hours.

1. Export data from the old database (5 minutes)
2. Download the export (1 minutes)
3. Import into local database for processing (1 minute)
   1. auth_user
   2. taggit_tag
   3. taggit_taggeditem
   4. django_redirect
   5. wdet_post
   6. wdet_post_authors
   7. wdet_show
   8. wdet_post_shows
   9. wdet_series
   10. wdet_post_series_set
   11. wdet_topic
   12. wdet_post_topics
   13. wdet_person
   14. wdet_asset
4. Generate import files (1 minute)
5. Reset WordPress (5 minutes) (don't forget to add the media and uploads symlinks and make sure copy is changed to rename in the wordpress importer)
6. Sync the media folder (5 minutes)
7. Import redirects (5 minutes) (to an import group)
8. Import users, categories, tags, and settings (5 minutes)
9. Import posts and attachments (estimated 4 hours):
   1. Part 1 - 20 minutes
   2. Part 2 - 20 minutes
   3. Part 3 - 20 minutes
   4. Part 4 - 20 minutes
   5. Part 5 - 20 minutes
   6. Part 6 - unknown
   7. Part 7 - unknown
   8. Part 8 - 30 minutes
   9. Part 9 - 20 minutes
   10. Part 10 - 30 minutes
   11. Part 11 - unknown (but shorter, likely 10 minutes)
10. Update author plugin boxed layout to use short_bio.
11. Remove proxy and fastcgi timeout overrides from /etc/nginx/conf.d/wdetcms.conf
12. Reset max_execution_time and memory_limit to defaults in php.ini

## Theming & Manually Created Pages

Estimated time is 2.5 - 3.0 hours

****Export:****
* ALL Pages 
* Elementor Templates
* Sidebar Templates
* All CSS
* Function.php
* header.php

**Import**
* ALL Pages 
* Elementor Templates
* Sidebar Templates
* All CSS
* Function.php
* header.php

**Setup**
SETUP Content boxes for pages.

**Install and activate**
* Theme & Child 
* Plugins 
* Custom PHP

**Feeds **
* Provide Jacobs updated RSS list (mobile app)
* Update NPR Digital RSS links and log access
## User Access Updates - estimated time: 5 minutes
* Convert website "subscribers" to "authors" based on website user list
## Pre-Launch Content Review - estimated time: 1.5 - 2 hours
* Update Customizer - 20 minutes
* Non-post reviews - 40 minutes
* Verify fonts
* Homepage layout
* Header/Global Nav
* Footer
* Sidebars
* Check show, podcast and series landing pages

* Verify post information - 50 minutes
_* Headline, Audio Player, Featured Image, Byline, Publish Date, Lead-In (excerpt), Categories, Inline Image, Author_
* Verify that shows/podcasts/series categories are linking to the pages, not the blogs

* Update shows, podcasts and series to have related content modules

