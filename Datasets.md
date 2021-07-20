# Description

Datasets are units where the data is published. As explained in 'Home Page', there are two types of keys that the extension understands and knows what to do with them:

* is_data_store: has the purpose of defining a dataset as a datastore to the questionnaires’ responses;

* is_templating: has the purpose of defining a dataset as a survey datastore.

# Create Dataset

To create a dataset, first, the user must have at least one organization and permission to do so. If so, the user has two possible paths:
  * Go to the organization's page, click in the organization where he wants to add it, and then click on the button 'Add dataset';

  * Go directly to the dataset's page, where the button 'Add dataset' is available. The organization is posteriorly chosen in the form.


[[https://github.com/urbanplatform/ckan-custom-forms/blob/development/ckanext/citiesQuest/public/wiki/add_dataset_btn.png|Add dataset button]]

After being redirected to the dataset's creation page, the rendered form can be normally filled with the information wanted by the user. Remember that the name of the dataset must be unique, or the platform will alert the user, and the dataset will not be created.

In the last part of the form, there is the 'Custom Fields'. Here, the user must define the dataset's type by choosing one of the available types listed in the helping section (left side of the form). If the user creates the dataset without any custom field, the extension will ignore it. The following image shows the creation of a 'templating' dataset.

[[https://github.com/urbanplatform/ckan-custom-forms/blob/development/ckanext/citiesQuest/public/wiki/part_datasets.png|Custom Fields in Dataset creation]]

_Note: If the dataset is private, only the users from the same organization will have access to it. This security layer can be done on the resource's levels as well._

Right after the dataset creation, the platform asks for the inclusion of, at least, one resource in the dataset. By using the 'Upload' button, choose one JSON file with the correct structure for templating, and upload it. The following image is an example of how the form is after uploading a file and change the name.

[[https://github.com/urbanplatform/ckan-custom-forms/blob/development/ckanext/citiesQuest/public/wiki/create_resource.png|Create resource]]

The name must be unique and the description is not mandatory. The 'Format' field does not need to be filled because CKAN automatically recognizes the file format and attributes it.

Now, just click on 'Add' button, and the resource is created.

**_On the left side of the form, there is a small guide. There, it's possible to download a PDF file and a JSON file. The first one contains all the steps to the questionnaire creation in SurveyJS. At the end of the guide is the JSON file that can be downloaded and imported to SurveyJS as a default example, which should be adjusted regarding the user's needs._**
