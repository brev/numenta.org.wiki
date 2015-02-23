# Table of Contents

1. [Top](Redesign-Spring-2015/)
1. [Overview](Redesign-Spring-2015/#overview)
  1. [Previous Site](Redesign-Spring-2015/#previous-site)
  1. [New Site](Redesign-Spring-2015/#new-site)
  1. [Visitor Aspects](Redesign-Spring-2015/#visitor-aspects)
  1. [Visual Design Goals](Redesign-Spring-2015/#visual-design-goals)
  1. [Technology Goals](Redesign-Spring-2015/#technology-goals)
1. [Info Hierarchy](Redesign-Spring-2015/#info-hierarchy)
1. [Site Structure](Redesign-Spring-2015/#site-structure)
  1. [Navigation](Redesign-Spring-2015/#navigation)
  1. [Pages and Sections](Redesign-Spring-2015/#pages-and-sections)
1. [Effort](Redesign-Spring-2015/#effort)
  1. [Design](Redesign-Spring-2015/#design)
  1. [Develop](Redesign-Spring-2015/#develop)


# Overview

### Previous Site

* [Previous Design and Content](https://web.archive.org/web/20150124095826/http://numenta.org/)
* [Previous Sitemap](https://docs.google.com/a/numenta.com/drawings/d/1haT82gO9BkA3nutYQhEN-DnrlRc1CF1NuZmpznXwr9o/edit?usp=sharing)  
* [Previous Traffic Map](https://docs.google.com/a/numenta.com/drawings/d/12JcNWn0QscE9f7PRIJIzDg5oFKqtsBOmwUPTThmmXU8/edit?usp=sharing)

### New Site

* [New Sitemap](https://docs.google.com/a/numenta.com/drawings/d/1I40orEWNoTVowNT7CrN5m1MWAmmdgVZahVWs3IodsLo/edit?usp=sharing)
* New Tasks:
  * [Kanban Board](https://waffle.io/numenta/numenta.org)
  * [Design Task Issues](https://github.com/numenta/numenta.org/issues?q=redux+in%3Atitle+is%3Aopen+is%3Aissue+label%3Adesign)
  * **TBD** [Development Task Issues](https://github.com/numenta/numenta.org/issues?q=redux+in%3Atitle+is%3Aopen+is%3Aissue+label%3Aenhancement)

### Visitor Aspects

* First Time (50%) `vs` Heavy Returning
* [NuPIC Consumer Engagement Strategy](https://github.com/numenta/nupic/wiki/NuPIC-Consumer-Engagement-Strategy)
  * Consumer `vs` Contributor
  * Beginner `...` Expert
* Info Hierarchy (more below)

### Visual Design Goals

* Mobile First
* Navigation to always include ICON + TEXT pairs
* Serious Accessibilty focus. This is key for a serious open source project.
* Inspiration: [Cap'N Proto](https://capnproto.org/) [Ansible](http://www.ansible.com/) [Couchbase](http://www.couchbase.com/) [Kubernetes](http://kubernetes.io/) [Taiga](https://taiga.io/)

### Technology Goals
  
* No backend technology changes required.
* Frontend technologies to be slightly modernized.
  * Start with the core I have on http://numenta.com
  * [WebPack](http://webpack.github.io/) to manage/load assets
  * [BEM](http://csswizardry.com/2013/01/mindbemding-getting-your-head-round-bem-syntax/) CSS syntaxing
* Support a wide variety of clients! This is key for a serious open source project.
  * This means old/crazy browsers should be able to navigate the meat of the site easily.


# Info Hierarchy

### 0 Social

Social will be intermixed heavily throughout:

### 1 Intro

* Basics in Header:
  * Logo
  * "NuPIC"
  * "Numenta Platform for Intelligent Computing"
* Placed at top of HOME page: 
  * Flash introduction to NuPIC. 
    * The lightspeed Who, What, When, Where, Why and How of NuPIC.
    * Further features and info.
    * Further guidance to: Start, Docs, Theory, Community, and Latest 

### 2 Start  

* Getting started with NuPIC. 
* This will be near the top of HOME page. 
* Help visitor Install and Run NuPIC, quick and easy.
  * Need to handle cross-platform instructions.
* Link to Docs, Theory, and Community content (below).

### 3 Docs

* NuPIC Code Documentation and Tech Reference. 
* Small intro on the HOME page with links to many other specific DOCS pages under this section. 
* From Beginner Tutorials, to Advanced Topics and guides. 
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


# Site Structure

## Navigation

#### Header

* Brand
  * Logo (link to HOME)
  * "NuPIC" Title
  * "Numenta Platform for Machine Intelligence"
* Nav Links:
  * Start
  * Docs
  * Theory
  * Community
  * Latest
* Search
* Other Links:
  * DOWNLOAD big button?
  * Help: Link to COMMUNITY:Contact
  * FAQ
* Breadcrumb Trail when in sub-pages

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
  * Help: Link to COMMUNITY:Contact
  * FAQ
  * Privacy Policy
  * Terms of Usage
  * Sitemap
* Copyright


## Pages and Sections

> **[New Sitemap](https://docs.google.com/a/numenta.com/drawings/d/1I40orEWNoTVowNT7CrN5m1MWAmmdgVZahVWs3IodsLo/edit?usp=sharing)**

_If any of the non-page Sections below become too complex, they'll be given their own subpage instead._

#### HOME `/`

* Welcome! Intro Hero: 
  * Flash short text description:
    * "NuPIC is an open source platform and community for true Machine Intelligence. NuPIC learns patterns, predicts values, and detects anomalies found in streams of data. Based on biological principles of the brain, NuPIC models data in the same manner as the human neocortex."
      * Open For All and Free - LICENSE:OpenSource
      * community - Link to: COMMUNITY
      * patterns/anoms - Link to: START or DOCS
      * Brain/Neuro - link to THEORY
  * Longer or other text/etc NuPIC descriptions:
    * Who What Why Where How simple
    * Features
    * Unique
    * Why this is important.
    * Quotes/Praise
  * Small Nav restate links:
    * "Next, get STARTed! Then, DOCS, THEORY, COMMUNITY or LATEST for funs!"
* Start - Get started! Install and run. `/#start`
  * Pre/Req
  * Link to DOWNLOADS page   ("Download NuPIC 0.1")
    * or, Link to DOCS:Repos/Src and DOCS:Build  
  * Widget to switch Instructions between target Platforms
    * Notes:
      * JS to auto-detect browser situation and auto-display best guess
    * Details:
      * pip/Install, Docker, etc.
      * Run Examples
      * Run Tests
        * Lead 2 DOCS:Build and FAQ
* Docs `/#docs` - lead+link into DOCS page/sections
* Theory `/#theory` - lead+link into THEORY page/sections
* Community `/#community` - lead+link into COMMUNITY page/sections
  * Mailing List signup block?
* Latest `/#latest` - lead+link into Blogs, News, etc.

#### DOCS `/docs/`

* Hero
  * Link back to START, DOWNLOADS, 
* Build `/docs/#build`
  * Repos/Src link-or-share with COMMUNITY:Project
  * help link: COMMUNITY:Contact
* Test `/docs/#test`
* Tutorials/Examples `/docs/#examples`
* Guides/Manuals/Code Snippets `/docs/#guides`
* APIs/Reference `/docs/#reference`
* Wiki
* FAQ link
* Help link > COMMUNITY:Contact
* Link to THEORY and COMMUNITY

#### THEORY `/theory/`

* Hero
* NuPIC `/theory/#nupic`
  * Who What Why Where When How detailed
  * Expanded Feature Lists? Elucidate short homepage nuggets.
    * Unique, Streaming, Fast vs Big Data, For All, Open Source
* Neuro/Brains `/theory/#neuro`
* HTM `/theory/#htm`
  * Online Learning
  * SDRs
* Quotes/Praise
* @ Theory Mailing List signup bar
* Whitepaper `/theory/#whitepaper`
* Intro+link to COMMUNITY:RoadMap
* Intro+Link to COMMUNITY:Licenses
* Wiki
* FAQ
* Lead 2 COMMUNITY

#### COMMUNITY `/community/`

* Hero
* Mission `/community/#mission`
* Get Involve / Contrib - how to help / Contrib Guidelines `/community/#contrib`
  * link to contrib license
* Project `/community/#project`
  * Build Status
    * And link/relate to DOWNLOAD:Stats
  * Repos/Src
  * Bugs, Iss, PR
* Team `/community/#team`
  * Major Bios
  * Committers list
  * Contributors list
* Contact `/community/#contact` (aka Help!)
  * Mailing Lists
  * IRC/Chat
  * Groups
  * Meetups
  * Other Contact methods, etc.
  * Links: to FAQ, DOCS, START, other Help methods, etc.
* Roadmap / What's Next `/community/#roadmap`
* Overview/Link: COMMUNITY:CONTENT `/community/content/`
* Link: Codes of CONDUCT `/community/conduct/`
  * link to Hackathons etc
* LICENSE `/community/#license` 
  * Open Source desc
  * Dual-License and other
  * Patents
  * CONTRIButor license `/community/license/contrib/` - link back to contrib guidelines
  * Translations
* Link: Wiki, FAQ, DOCS

#### LATEST

* BLOG `/blog/`
  * BLOGITEMs `/blog/*`
* NEWS `/news/`
  * NEWSITEMs `/news/*`
* EVENTS `/events/`
  * Non-detail-page events:
    * Calendar
    * Sprint Plan or Development Progress Review (every other week)
    * Open Office Hr (1x month)
  * EVENTITEMs `/events/*`
    * Types (how to relate to NEWS and BLOGs?) ???
      * HACKathons (2x year)
      * Meetups (hackathon, random, every 2 or 3 months)
      * other (SON) / etc.
    * Pages should contain:
      * Maps + Geo
      * Link to codes of CONDUCT
* MEDIA `/media/`
  * MEDIAITEMs `/media/*`

#### Other

* DOWNLOAD `/download/`
  * design ideas
    * http://www.couchbase.com/nosql-databases/downloads
    * https://www.google.com/chrome/browser/desktop/index.html - more of an upsell page, with link to modal download selector. simple/modern = 1 big button, version detailed inside, link to others.
    * http://www.videolan.org/vlc/index.html
    * https://owncloud.org/install/
  * JS Autodetect and move best option to top!
  * **1=** Platforms: Mac, Windows, Linux (and sub-flavors??)
    * Bins download: Pkgs/Formats: tgz, zip, pip, yum, brew, Docker, etc.
      * Checksums and instructions ?
    * Source download
  * **2=** Versions: 0.2 (Latest!), 0.1, 0.0a, etc.
    * Stable vs Devel
    * Release notes
  * What's next after Downloading? link: START, DOCS
  * Stats? Download/Install/Usage/etc
    * Link/Relate to COMMUNITY:BuildStatus ?
  * Ports `/download/#ports`
* SEARCH results `/search/`
* FAQ `/faq/`
* PRIVACY policy `/community/license/privacy/`
* TERMS of usage `/community/license/terms/`
* SITEMAP `/sitemap/`
* 404 error page `/*`


# Effort

### Project Design

1. **DONE** Sync with Matt
1. **DONE** Brev familiarize with old site: Sitemap, Traffic, Analytics, etc.
1. **DONE** Initial explorations on visual design (other cool sites), fonts, etc.
1. **DONE** Finish this document (new info hierarchy, etc)
1. **DONE** Finish [New Sitemap](https://docs.google.com/a/numenta.com/drawings/d/1I40orEWNoTVowNT7CrN5m1MWAmmdgVZahVWs3IodsLo/edit?usp=sharing)
1. **DONE** Create and Start [Design GitHub Issues](https://github.com/numenta/numenta.org/issues?q=redux+in%3Atitle+is%3Aopen+is%3Aissue+label%3Adesign)

### Project Development

1. Create [Development GitHub Issues](https://github.com/numenta/numenta.org/issues?q=redux+in%3Atitle+is%3Aopen+is%3Aissue+label%3Aenhancement)
  1. Develop: Fork and Extract code skeleton from old site to start with. Test suite. Build. etc.
    1. old /tools/, /docs/ dirs?
  1. URL Rewrites (old sitemap => new sitemap)
  1. ...
  1. Develop: Tests as we go along
  1. Develop: Transition old site content to new site!
  1. Feedback on Staging site from stakeholders and Iterations
  1. Feedback on Staging site from Community ?? and Iterations ??
  1. Launch!!
  1. RSS Feeds all good?
  1. Install advanced Google Analytics asset tracking JS
  1. Install Sitemap.xml plugin
  1. Validations html, etc.
  1. Accessibilty audit + Iterations
  1. Bad URL report + rewrite fixes
  1. Schema.org JSON-LD
  1. Hackathon slides JS update