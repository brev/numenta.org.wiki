**WIP !!!**

# Numenta.org Redux Spring 2015


## Context

### Previous Site

* [Previous Design and Content](https://web.archive.org/web/20150124095826/http://numenta.org/)
* [Previous Sitemap](https://docs.google.com/a/numenta.com/drawings/d/1haT82gO9BkA3nutYQhEN-DnrlRc1CF1NuZmpznXwr9o/edit?usp=sharing)  
* [Previous Traffic Map](https://docs.google.com/a/numenta.com/drawings/d/12JcNWn0QscE9f7PRIJIzDg5oFKqtsBOmwUPTThmmXU8/edit?usp=sharing)

### Visitor Aspects

* First Time (50%) `vs` Heavy Returning
* [NuPIC Consumer Engagement Strategy](https://github.com/numenta/nupic/wiki/NuPIC-Consumer-Engagement-Strategy)
  * Consumer `vs` Contributor
  * Beginner `...` Expert
* Info Hierarchy (more below)

### Technology
  
* No backend technology changes required.
* Frontend technologies to be slightly modernized.
* Support a wide variety of clients! This is key for a serious open source project.
  * This means old/crazy browsers should be able to navigate the meat of the site easily.

### Design

* Mobile First
* Navigation to always include ICON + TEXT pairs
* Serious Accessibilty focus. This is key for a serious open source project.

## Info Hierarchy

### 0 Social

Social will be intermixed heavily throughout:

### 1 Intro

* Flash introduction to NuPIC. 
* Placed on header of every page. 
* Further intro details at top of HOME page. 
* The lightspeed Who, What, When, Where, Why and How of NuPIC.

### 2 Start  

* Getting started with NuPIC. 
* This will be the main content at top of HOME page. 
* Help visitor Install and Run NuPIC, quick and easy.
* Link to Docs, Theory, and Community content (below).

### 3 Docs

* NuPIC Code Documentation and Tech Reference. 
* Small intro on the HOME page with links to many other specific DOCS pages under this section. 
* From Beginner Tutorials to Advanced Topics and guides. 
* Link to Theory and Community content (below).

### 4 Theory

* NuPIC Theory, Neuroscience, Brains. 
* Small intro on the HOME page with links to many other specific THEORY pages under this section. 
* SEO Topic pages. 
* Link to Docs and Community content.

### 5 Community

* Visitors can give back and contribute to the community. 
* Small intro on the HOME page with links to many other specific COMMUNITY pages under this section. 
* Drive visitor from Watcher/Beginner to Committer/Expert
  * [NuPIC Consumer Engagement Strategy](https://github.com/numenta/nupic/wiki/NuPIC-Consumer-Engagement-Strategy)
* Link to Docs, Theory, and Community content (above).

### 6 Latest

* Latest updates about NuPIC, Theory, and Community. 
* Blogs
* News
* Events
* Media


## Site Structure

### Navigation

#### Header

* Brand
  * Logo (link to HOME)
  * "NuPIC" Title
  * "Numenta Platform for Machine Intelligence"
  * Flash short text NuPIC Intro description.
* Search
* Nav Links:
  * Start
  * Docs
  * Theory
  * Community
  * Latest
* Other Links:
  * Help
  * FAQ

#### Footer

* Social Links
* About Numenta
  * Grok core
  * Other Apps
* Nav Links:
  * Intro
  * Start
  * Docs
  * Theory
  * Community
  * Latest
* Other Links:
  * Help
  * FAQ
  * Privacy Policy
  * Terms of Usage
  * Sitemap
* Copyright

### Pages and Sections

> _Key:_

> Page = **PAGE `/url/`**

> Link = TBD


#### HOME `/`

* Intro: Longer text/etc NuPIC Intro descriptions.  (OWN PAGE?!)
  * Topics??
    * (Could put some at top, and some at bottom before footer?)
    * Features
    * Mission
    * Brain/Neuro
    * Who What Why Where How simple
    * Unique
    * Open
    * Quotes/Praise
    * For All
    * What’s next
* Start - Get started! Install and run. (OWN PAGE?!)
  * Topics??
    * Pre/Req
    * pip/Install
    * Downloads link
    * Run
    * Repos/Src  
    * src D/L
    * Build
    * Test
    * Simple Mod
    * Lead 2 Docs and FAQ
* Docs
* Theory
* Community
* Latest

#### DOCS `/docs/`

* Index
* sub-pages `/docs/*`
  * Examples
  * Tutorials
  * Guides
  * Docs
  * API
  * Manuals
  * Code Snipps
  * Wiki
  * Downloads
  * Bugs, Iss, PR
  * FAQ
  * Lead 2 Theory and Comm

#### THEORY `/theory/`

* Index
* sub-pages `/theory/*` or SEO pages? `/*`
  * NuPIC
  * Brain/Neuro
  * HTM
    * Hero
    * Online Learning
    * SDRs
  * Whitepaper desc and link!
  * Features
  * Who What Why Where When How detailed
  * Unique
  * Streaming
  * Fast vs Big D
  * For All
  * Open
  * Quotes/Praise
  * What’s next
  * Licenses
  * Wiki
  * FAQ
  * Lead 2 Community

#### COMMUNITY `/community/`

* Index
* sub-pages `/community/*`
  * GET STARTED link
  * Downloads 
  * Get Involve / Contrib - how to help
  * Team
  * COMMITTERS list `/community/committers`
  * CONTRUBUTORS list `/community/contributors`
  * Contrib Guidelines
  * Community CONTENT `/community/content`
  * Build Status
  * Mission Full
  * Roadmap / Next
  * Repos/Src
  * Build, Test, Mod
  * Bugs, Iss, PR
  * LICENSES `/community/license`
    * Licenses
    * Patents
    * CONTRIButor license `/community/license/contrib`
    * Translations
  * Wiki
  * FAQ
  * Mailing LISTS `/community/lists`
  * Other Xmit / Groups / Comms
  * IRC/Chat -CONTACT
  * Codes of CONDUCT `/community/conduct`

#### LATEST

* BLOG `/blog/`
  * BLOGITEMs `/blog/*`
* NEWS `/news/`
  * NEWSITEMs `/news/*`
* EVENTS `/events/`
  * EVENTITEMs `/events/*`
  * topics??
    * Maps + Geo
    * Link to codes of CONDUCT
    * Calendar
    * Meetups
    * Sprint Plan
    * Open Office Hr
    * HACKathons `/events/hack/*` ??
    * SON seasons of nupic `/events/son/*` ??
* MEDIA `/media/`
  * MEDIAITEMs `/media/*`

#### Other

* DOWNLOAD `/download`
  * Versions
  * Platforms
  * Binaries/Fmts
  * Packages
  * Stable/Devel
  * Latest
  * Stats
  * Notes
  * Checksums
  * PORTS `/download/ports`
* SEARCH results `/search`
* FAQ `/faq`
* HELP `/help`
* PRIVACY policy `/privacy` legal sub?
* TERMS of usage `/terms` legal sub?
* SITEMAP `/sitemap`


## Effort

1. Design
  1. Prep
    1. -Sync with Matt-
    1. Matt recent Hackathon/Event changes merge in
    1. Finish this document (new info hierarchy, etc)
    1. Finish new Sitemap
    1. Styleguide!
    1. **Create JIRAs!!**
  1. Design page XXX - Strong Calls to Action!!
  1. Design page XXX
  1. Feedback on Designs from stakeholders and Iterations
  1. Feedback on Designs from Community ?? and Iterations ??
1. Develop
  1. Develop page XXX
  1. Develop page XXX
  1. Feedback on Staging site from stakeholders and Iterations
  1. Feedback on Staging site from Community ?? and Iterations ??
  1. Install Sitemap.xml plugin
  1. Schema.org JSON-LD
  1. RSS Feeds all good?
  1. Bad URL report + rewrites
  1. old /tools/, /docs/ dirs?
  1. Hackathon slides JS update
  1. Validations html, etc.
  1. Accessibilty audit + Iterations