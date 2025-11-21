RNA3DB allows users to create custom datasets based on existing releases, without having to rebuild everything from scratch. 

# Customising vs. Building from scratch
If you wish to add structures that were not parsed as part of the latest release (e.g. unpublished or unreleased structures that were not in the PDB at the time we downloaded and parsed the data), you will need to [build RNA3DB from scratch](https://github.com/marcellszi/rna3db/wiki/Building-RNA3DB-from-scratch). 

However, if you just wish to customise some options, such as set different filtering properties, experiment with E-value thresholds, or use a different training/testing split ratio, you can simply customise RNA3DB as described in this article.

# Installation
Before starting, make sure you have [installed RNA3DB](https://github.com/marcellszi/rna3db/wiki/Installation).

# Downloading the required data
You will need to start by downloading `rna3db-jsons.tar.gz` and `rna3db-cmscans.tar.gz ` from one of the [existing releases](https://github.com/marcellszi/rna3db/releases). We recommend using the [latest release](https://github.com/marcellszi/rna3db/releases/latest/).

> [!NOTE] 
> If you do not want to use the our settings for the Infernal homology search, you will need to follow the guide for [Homology search](https://github.com/marcellszi/rna3db/wiki/Building-RNA3DB-from-scratch#homology-search) under [Building RNA3DB from scratch](https://github.com/marcellszi/rna3db/wiki/Building-RNA3DB-from-scratch). Note that this step is especially time consuming.

# Getting started
The steps to run RNA3DB's pipeline to build the dataset are:
1. [Parse](https://github.com/marcellszi/rna3db/wiki/Command-line-help#parse)
2. [Filter](https://github.com/marcellszi/rna3db/wiki/Command-line-help#filter)
3. [Cluster](https://github.com/marcellszi/rna3db/wiki/Command-line-help#cluster)
4. [Split](https://github.com/marcellszi/rna3db/wiki/Command-line-help#split)

If you wish to customise a specific step only, you will need to re-run all subsequent steps. For example, if you reduce the max resolution of included chains via the `--max_resolution` flag of the filter step, you will also need to re-run both the cluster and split steps.

Fortunately, since we can almost always reuse `parse.json` (the output of the parse step), and the `*.tbl` files (from the [Homology search](https://github.com/marcellszi/rna3db/wiki/Building-RNA3DB-from-scratch#homology-search)) from existing releases, customising the options is very fast.

For help on what options can be customised at each step, please see the [Command line help](https://github.com/marcellszi/rna3db/wiki/Command-line-help).

## Example
Let's say you wanted to customise RNA3DB to include structures up to a resolution of 10.0 Å (rather than the default 9.0 Å). 

First, we start by running the filter step on the downloaded `filter.json` from `rna3db-jsons.tar.gz`:
```sh
$ python rna3db filter --max_resolution 10.0 rna3db-jsons/parse.json output/filter.json 
```
Now you have produced `output/filter.json`, which we can now use for the clustering step. Recall that we must perform all subsequent steps, even if we do not wish to customise the dataset further. So we must now run:
```sh
$ python rna3db cluster output/filter.json output/cluster.json --tbl_dir rna3db-cmscans/
```
The final step is to create a training/testing [split](https://github.com/marcellszi/rna3db/wiki/Command-line-help#split). This can be done by running,
```sh
$ python -m rna3db split output/cluster.json output/split.json
```