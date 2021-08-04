# Customizing radiant.data

[[https://raw.githubusercontent.com/hermandr/radiant.data/master/docs/reference/radiant.data.manage.png|alt=radiant.data.manage]]

## Folder Structure of radiant.data

```
radiant.data
├───build
├───data
├───docs
│   ├───articles
│   │   └───pkgdown - many files
│   ├───news
│   └───reference
├───inst
│   └───app - shiny app ui.R and server.R
│       ├───rsconnect
│       │   └───shinyapps.io
│       │       └───vnijs
│       ├───tools
│       │   ├───app
│       │   ├───data - ui and server files for each of the menus
│       │   └───help
│       │       └───figures
│       └───www
│           ├───imgs
│           ├───js
│           └───scpt
├───man
├───R
├───tests
│   └───testthat
│       └───data
└───vignettes
    └───pkgdown
        └───images
```
### folder inst/app (according to startup sequence)

1. global.R

    [Import libraries](https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/global.R#L176).  Add packages to import here.

    Definition of [Navigation UI for this module](https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/global.R#L495)

    Definition of [Shared UI across all modules](https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/global.R#L508)

1. ui.R
    
    Navigation UI

    Shared UI 

    Help menu
    
1. server.R

    [Source files](https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/server.R#L5) 

    init.R - functions to set initial values and take information from r_state

    radiant.R - function to save app state on refresh or crash

    tools/app/*R - shared radiant functions

    tools/data/*R - functions for this module

### folder inst/app/tools/data
* data.ui.R - Shiny interface for data tabs
* manage_ui.R
    * manage.R - functions related to manage_ui
* view_ui.R
* visualize_ui.R
* pivotr_ui.R
* explore_ui.R
* transform_ui.R
* combine_ui.R

## Modify to load dataset from Azure ML dataset repository
![azureml dropbox](https://github.com/hermandr/radiant.data/blob/9378b3edd41a65f3fefc10a914edf7be5e8b3aa6/docs/reference/azureml_dropbox.png)
1. Login to azureml
2. Get catalog of datasets available and show in dropbox
3. Load dataset selected in dropdown

### manage_ui.R

1. User selects Azure ML dataset in Load data type drop box
2. login is performed 
3. Catalog of datasets is displayed in the next drop box

![dropbox1](https://github.com/hermandr/radiant.data/blob/21ba0283f941b9f8a149ffb4965c09018986ef13/docs/reference/azureml_dropbox1.png)

4. User selects multiple datasets to load
4. User clicks on load button

![dropbox2](https://github.com/hermandr/radiant.data/blob/99d91b298b4a35a66c540dc7e2ba68d77582f5f9/docs/reference/azureml_dropbox2.png)

Code for [Azure ML load dataset](https://github.com/hermandr/radiant.data/blob/b2df4ee158d1288d4fce0a712646ec9390936488/inst/app/tools/data/manage_ui.R#L168)


### manage.R

[login_get_ws()](https://github.com/hermandr/radiant.data/blob/b2df4ee158d1288d4fce0a712646ec9390936488/inst/app/tools/data/manage.R#L212)

[get_dataset_catalog()](https://github.com/hermandr/radiant.data/blob/b2df4ee158d1288d4fce0a712646ec9390936488/inst/app/tools/data/manage.R#L224)



