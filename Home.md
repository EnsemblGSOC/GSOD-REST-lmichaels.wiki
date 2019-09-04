# Getting started with the Ensembl REST API

[Introduction](#introduction)

[A quick example](#a-quick-example)

[How URLs are structured](#how-urls-are-structured)

[Required and optional parameters and how to find them](#required-and-optional-parameters-and-how-to-find-them)

[Additional training resources](#additional-training-resources)


## Introduction

The Ensembl REST API provides language agnostic programmatic access to genomic data on the Ensembl database.

**Need help on this part**  -->

In practical terms, this API lets you:

* Do X. This includes doing sub-tasks a, b, and c.

* Do Y. This includes doing sub-tasks such as d, e, and f.

* and so on.


## A quick example

First, **test your connection**:

http://rest.ensembl.org/info/ping?content-type=application/json

If you get something that looks like this:

`"ping":1`

That means that everything is working properly.

**Do a simple lookup:**

Find the species and database for a single identifier, for example, gene, transcript, or protein.

The syntax for this is:

`GET lookup/id/:id`

The one required `id` parameter is the Ensembl-generated stable ID.

Ensembl assigns stable IDs to features (such as genes, transcripts, and proteins) to unambiguously identify these features in the Ensembl database. Although feature names can change, stable IDs continue to refer to the same genomic features.

For example, to get the Ensembl stable ID of the HGNC gene code `ABCA1`:

Point your browser to http://www.ensembl.org/index.html?redirect=no

In the search box, type in `ABCA1`.

You will get the following resulting page:

http://www.ensembl.org/Homo_sapiens/Gene/Summary?db=core;g=ENSG00000165029;r=9:104781006-104928155

The page's heading lists the gene code `ABCA1` followed by the Ensembl stable ID, which is `ENSG00000165029`

Pass in the stable ID to get the lookup results -- just type this into your browser:

http://rest.ensembl.org/lookup/id/ENSG00000165029?expand=1;content-type=application/json

Your results should look something like this:

```

{
  "source": "ensembl_havana",
  "display_name": "ABCA1",
  "species": "homo_sapiens",
  "object_type": "Gene",
  "version": 16,
  "description": "ATP binding cassette subfamily A member 1 [Source:HGNC Symbol;Acc:HGNC:29]",
  "assembly_name": "GRCh38",
  "start": 104781006,
  "db_type": "core",
  "Transcript": [
    {
      "version": 8,
      "object_type": "Transcript",
      "Translation": {
        "id": "ENSP00000363868",
        "end": 104903679,
        "Parent": "ENST00000374736",
        "object_type": "Translation",
        "length": 2261,
        "db_type": "core",
        "start": 104784315,
        "species": "homo_sapiens"
      },
      "display_name": "ABCA1-202",
      "species": "homo_sapiens",
      "Exon": [
        {
          "version": 2,
          "end": 104928155,
          "object_type": "Exon",
          "strand": -1,
          "seq_region_name": "9",
          "id": "ENSE00001810407",
          "db_type": "core",
          "start": 104927935,
          "species": "homo_sapiens",
          "assembly_name": "GRCh38"
        },
        {
          "end": 104903771,
          "version": 1,
          "object_type": "Exon",
          "strand": -1,
          "seq_region_name": "9",
          "id": "ENSE00002201214",
          "db_type": "core",
          "species": "homo_sapiens",
          "start": 104903614,
          "assembly_name": "GRCh38"
        },



...



],
      "source": "havana",
      "strand": -1,
      "is_canonical": 0,
      "seq_region_name": "9",
      "end": 104928139,
      "Parent": "ENSG00000165029",
      "id": "ENST00000374733",
      "biotype": "protein_coding",
      "logic_name": "havana",
      "start": 104861438,
      "db_type": "core",
      "assembly_name": "GRCh38"
    }
  ],
  "id": "ENSG00000165029",
  "logic_name": "ensembl_havana_gene",
  "biotype": "protein_coding",
  "seq_region_name": "9",
  "strand": -1,
  "end": 104928155
}

```

**Do this in cURL**

To be provided

**Do this in Python**

To be provided


## How URLs are structured


## Required and optional parameters and how to find them


## Additional training resources

* Link to training page

* Info on helper_functions that are used in the training course

