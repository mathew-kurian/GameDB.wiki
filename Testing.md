<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->


- [Testing](#testing)
  - [Model Tests](#model-tests)
    - [Querying](#querying)
    - [Tuning](#tuning)
      - [Indexing](#indexing)
      - [Consistency](#consistency)
  - [Usability Tests](#usability-tests)
    - [Compatibility](#compatibility)
    - [Caching](#caching)
  - [Rest API Tests](#rest-api-tests)
    - [Discuss different components here...](#discuss-different-components-here)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Testing

The primary goal of testing is the verify the performance and accuracy of the system.

### Model Tests

The current unit tests include measures to assure that the correctness of information is retained after input into the models. In other words, the model is queried to ensure that new elements have been added properly. Multiple tests have been written for each of the models implemented, representing work from different team members.

#### Querying

The unit tests that we have written serve to ensure that queries to our database return the appropriate set of data. As we have mainly focused on implementing obtaining data models by ID, rigorously testing this functionality has been our primary focus. Through this method, we have ensured that queries by users on the website and through API calls be developers will return the correct data. As we progress into the next phase of the project, we will improve the capabilities of our queries, adding in the ability to obtain models by indexing their name. Once we have added this in, we will put in a sufficient number of unit tests to confirm that this new functionality would work as well.

####  Tuning

n addition to the minimum functionality, we hope to prove that our data model performs well. Since the team placed a requirement of 300ms (max duration) for each database query, the team has also focused on the execution time of each test. The following sections discuss some performance attributes that team took into consideration.

##### Indexing

One particular issue that might arise as the project becomes finalized is the query speed, especially on inner joins of multiple tables. As always, all entities need to be indexed correctly. One such case is with the `URLs` table which stores  different types of embeddable media i.e. videos and images. Since this data will be queried by type (and entity_id), the team has opted to put a secondary index.

```Python
class Url(Base, Serializer):
  # ...
  Index("entity_index", entity_id, entity, type)
```

##### Consistency
The team is also taking cautionary measures in make sure data is consistent by employing foreign key constraints. Additionally, the team has taken cautionary steps to avoid data duplication especially in the association classes. The workaround was to introduce "hybrid properties" using the SQLAlchemy Column Property API. Hybrid properties query during runtime as opposed to copying the data into a separate attribute.

```Python
GamePlatform.platform_image = column_property(
    select([Platform.images]).where(Platform.id == GamePlatform.platform_id).limit(1)
)
```

### Usability Tests

Since 4Play's primary use case is through its front-end, the team carefully inspected the interface across many environments to ensure readability. 

#### Compatibility

An important problem encountered in any web application project is that of maintaining compatibility across many browsers and many platforms. When we designed this project, we set out with the goal of providing accessibility to as many users as possible, so this was one problem we set out to solve in the most efficient and effective manner possible.

The first step we took was ensuring that our website was uniform and fluid across different platforms, specifically trying it against personal computers and cell phones. Supported browsers include Chrome, Firefox, and Safari both mobile and desktop versions. However, due to the lack of consistent CSS support in Internet Explorer and Edge, some rendering issues have been noticed. These issues were seen only sporadically on specific machines.

#### Caching

In order to reduce bandwidth and maximize the browser caching, the team leveraged content minification and image compression modules. The compression module focused on GZIPing the content before serving it to the client. This (if compatible with the browser) further reduces the webpage footprint. Ultimately, the team reduced the bandwidth to <1MB for the models/records pages as seen [here](http://tools.pingdom.com/fpt/#!/erPd3E/4playdb.me). The home page however has a larger footprint at [2.1MB](http://tools.pingdom.com/fpt/#!/0ptR8/4playdb.me/platforms). A combination of pre-processing and post-processing allowed the team to reduce the Rackspace server costs (albiet very small). Generally, the team has also noticed an initial page load time ~1.3s (cold cache) on average which provides a responsive experience. 

### Rest API Tests

The team has also performed some REST API tests. These tests were conducted by performing an HTTP Request to the server and ensuring the data matches the information in the DB. In doing so, the team verified the correctness of the serialization offered by the SQLAlchemy models. Additional metrics such as response time and status code were were verified.