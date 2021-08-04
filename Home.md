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
### Startup sequence
1. global.R
1. ui.R
1. server.R

### folder inst/app
1. global.R
[[https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/global.R#L176]]

[import libraries](https://github.com/hermandr/radiant.data/blob/8f2474a33db41a3c0aadecc57b7786a3b8705b67/inst/app/global.R#L176)

### folder inst/app/tools/data

### Manage data

#### manage_ui.R
#### manage.R

## Load data from Azure ML dataset repository

