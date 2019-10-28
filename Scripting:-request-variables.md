For the following examples, assume you want to make the following request in your script:

```

https://rest.ensembl.org/lookup/id/ENSG00000157764?content-type=application/json;expand=1

```

## Making a Request – Python

Make a string of the server (you will use this multiple times).

Make another string of the extension with all the parameters.

```

import requests, sys
server = "http://rest.ensembl.org"
ext = "/lookup/id/ENSG00000157764?expand=1"
r = requests.get(server+ext, headers={ "Accept" : "application/json"})
pprint (r)

```

## Making a Request – R

Make a string of the server (you will use this multiple times).

Make another string of the extension with all the parameters.

```

library(httr)
library(jsonlite)
server <- "http://rest.ensembl.org"
ext <- "/lookup/id/ENSG00000157764"
r <- GET(paste(server, ext, sep = ""), accept("application/json"))
r

```

