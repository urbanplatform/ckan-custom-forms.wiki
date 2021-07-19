# Description

Datasets are units where the data is published [3]. Each dataset can have one or more resources with different types of data (e.g. a dataset about air quality observations in a city can have two spreadsheets as different resources for two different years).  In order to differentiate each dataset, CKAN provides a specific dataset’s field ‘extras’. In the dataset’s creation and edit pages, the platform presents a set of key/value ‘Custom Fields’ where the admin can define whatever he wants. In our case, we have three types of keys:

* is_data_store: has the purpose of defining a dataset as a datastore to the questionnaires’ responses;

* is_templating: has the purpose of defining a dataset as a survey datastore.

_Note: when creating new datasets, do not forget to add the key and its value into 'Custom Field' input. You only need to fill one for each dataset._

### **is_data_store**
Datasets with this extra field will store data gathered from filling the questionnaires that were provided. Each questionnaire response is associated with a record and can be visualized by entering the resource and searching by id, username, questions or answers. All the resources can be automatically created, depending on the name of the questionnaire that it is associated with. In the following image, it is possible to see an example of a record and all the data recorded.
Figure 2 - Record of the data of one filled questionnaire

_Note: username and all the questions and corresponding answers are stored_

### **is_templating**
In order to allow CKAN to list questionnaires, a new dataset must be created with this extra field. Consequently, the resources within this type of dataset are associated with the questionnaires’ rendering.

For instance, if a user wants to add a new questionnaire for a certain community, it is mandatory to create a new resource in a dataset for 'templating'. Only then, a JSON file with the structure of the questionnaire can be uploaded to that resource (to be processed by the extension). 

