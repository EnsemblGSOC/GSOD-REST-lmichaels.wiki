## Overview

`Content-type` and `Accept`

HTTP allows the serving of different representations of a resource based on client preferences.

`Content-type` and `Accept` headers are how servers and clients negotiate what format they will communicate with. Examples are `text/html`, `text/plain`, `application/json`, `image/png`, etc.

The returned content-types can be specified in the header as accept (you will need to use content-type in URLs).

The [endpoint documentation pages](https://rest.ensembl.org/) list allowed content-types.

This page lists how you specify output formats:

https://github.com/Ensembl/ensembl-rest/wiki/Output-formats

## Examples

Here are some examples in Python, Perl, and R.
