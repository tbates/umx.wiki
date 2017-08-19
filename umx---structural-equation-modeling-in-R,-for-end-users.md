# Welcome to the umx wiki!

There are tutorials (under-construction) for `umx` [here](http://tbates.github.io)

**List of tips from [NEWS file](https://github.com/tbates/umx/blob/master/NEWS)**

* Show small estimated paths with `umx_parameters(model, "below", .1)`.
* `umx` can create simulated data. See `umx_make_MR_data` and `umx_make_TwinData`.
* `umxAPA` automates many common publication table and reporting tasks.
    * `lm` models can be turned into nice table and inline-report style 𝛽, CI[95%], and p-values,
    * `umxAPA` can create data.frame summaries of covariation means, SDs.., format CIs given beta and SE: Try it!
* In twin models (e.g. `umxACE`), `mzData` and `dzData` can contain unused variables: These will be removed for you!