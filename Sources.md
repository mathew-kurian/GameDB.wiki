<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Sources](#sources)
  - [GiantBomb and IGN](#giantbomb-and-ign)
  - [Google Images and Youtube](#google-images-and-youtube)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Sources
The team collected information through Restful APIs and scraping techniques as described in the sections below.

### GiantBomb and IGN

The main content was retrieved by writing a dependency downloader. The [script](https://github.com/bluejamesbond/cs373-idb/blob/master/scripts/giantbomb/download.js) uses the exposed RESTful API in order to understand the relationships between companies, platforms, and games. Once a game is downloaded, it downloads all the related entities. During the process, the team took cautionary steps in order backup the content on the fly and ensure the reliability of the downloaded content. The team also spent time normalizing the data for presentation in the front-end.

### Google Images and Youtube

Using a request module and CheerioJS, we were effectively able to mimic a browser in order to scrape information from Google. Due to API restrictions and minimal budget, the team relied on a naive parser to extract data from each website. Since Google employs anti-scraping protocols, the team was forced to use `timeouts` and `sleep` in order to collect the information in a timely and undetectable manner. However, some of the team members did have a temporary ban issued on their Google accounts while testing their scripts. The Google related scripts can be found [here](https://github.com/bluejamesbond/cs373-idb/tree/master/scripts/google).
