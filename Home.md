#' 1. make the function and parameter a bit more consistent.   polite.data df_polite
#'
#' 2. most names are in camelCase, but spacy.parser head_token_grab
#'
#' 3. For politenessPlot I suggest top.title have as a default top.title="".
#'
#' 4. As a general comment one should put parameters with defaults after those with no defaults.
#'
#' 5. generalize the plot so that the split parameter can be any dichotomous variable.
#'
#' 6. In dicTools.R polite.dicts is created. I think this object should (at a later point)
#'  be saved in a .Rda as detailed in http://r-pkgs.had.co.nz/data.html under Internal data.
