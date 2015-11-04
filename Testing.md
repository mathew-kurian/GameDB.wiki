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
  - [Rest API Testing](#rest-api-testing)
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

Testing from visual inspection..

#### Compatibility

Browser compatibility...

#### Caching

Browser caching and bandwidth - discuss page size and data minification. GZIP. 4Play uses HTML5 app-manifest

### Rest API Testing

#### Discuss different components here...
