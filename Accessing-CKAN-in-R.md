This is a short tutorial in using R to run a search for and directly use live open data through the [opendata.swiss](https://opendata.swiss) portal's API interface. Details of the API are documented at [handbook.opendata.swiss](https://handbook.opendata.swiss/support/api.html).

As a first step, we install the [ckanr library](https://github.com/ropensci/ckanr#ckanr) package, and activate it.

```r
install.packages("ckanr")
library('ckanr')
```

We can initialise the CKAN library with any Web-accessible open data portal simply by supplying the web link to the starting page.

```r
ckanr_setup(url = "https://opendata.swiss")
```

As a further exercise, try running the same code on [data.stadt-zurich.ch](https://data.stadt-zurich.ch) or [old.datahub.io](https://old.datahub.io).

If there are no connection errors, we are now ready to run a search to get some data packages:

```r
x <- package_search(q = 'name:arbeitslosenquote', rows = 1)
```

Note that on the Swiss server the titles are multilingual, so we extract just the German (de) title.

```r
x$results[[1]]$title$de
```

You can print the contents of `x$results`, use the [API reference](https://handbook.opendata.swiss/support/api.html), or the inspection tools of [R Studio](https://www.rstudio.com/) to see the full data contents.

To download live open data, now we can select the URL of the first resource in the first package:
```r
tsv_url <- x$results[[1]]$resources[[1]]$download_url
```

We wish to download the remote (Tab Separated Values) data file, and parse it in one step:

```r
raw_data <- read.csv(tsv_url, header=T, sep="\t")
```

At this point we are ready to draw a simple plot of the first and second column with visualization code such as:

```r
plot(raw_data[,2], raw_data[,1], type="b")
```

Get the full [example script](https://gist.github.com/loleg/aef3fd6aa91e2a65c80627bb0f29f49d) on GitHub.

_This document was adapted from materials from a lecture on [Advanced Studies in Data Analysis](https://www.ti.bfh.ch/cas-da) at the Berne University of Applied Science, as first posted on the [School of Data CH forum](https://forum.schoolofdata.ch/t/open-data-module-at-bfh-2018/435)._