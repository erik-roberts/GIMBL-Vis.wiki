## Configuration for DynaSim Plots
Use these settings for `gvConfig.txt` when using DynaSim plots:
```
defaultImagePath = "./*plots*/"
defaultImageRegexp = "#!{'^([^_]*)', 'sim(\d+)', 'plot(\d+_[^._]+)'}"
defaultPlugins = "#!{'gvMainWindowPlugin', 'gvSelectPlugin', 'gvPlotWindowPlugin', 'gvImageWindowPlugin', 'gvDsPlotWindowPlugin'}"
defaultDsPlotImportMode = "withPlot"
```

## Setting default window positions:
Template:
`pluginName_Position = "#![x   y   w   h]"`, with values in pixels

Example:
`gvMainWindowPlugin_Position = "#![0   600   500   400]"`