This page aims to provide a transparent history of changes operated on ``ows4R``.
The changes are accessible:
* by main milestone of development (currently Milestone 0.1)
* by package version: Versions of ows4R follow the following format: **<major_version>.<minor_version>-<revision_number>** For example: 0.1-1 is the 1st revision of ``0.1``. For each package version, a tag will indicate if the package has been submitted on CRAN or not.
* by type of issues: **Corrections**, **Enhancements**, **New features**


# **[ows4R 0.1](https://github.com/eblondel/ows4R/issues?milestone=1)** - ONGOING

## **_0.1-1_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-unavailable-orange.svg)](https://cran.r-project.org/package=ows4R)

**Corrections**

* [#12](https://github.com/eblondel/ows4R/issues/12) Issue with maxRecords parameter scope in getRecords
* [#13](https://github.com/eblondel/ows4R/issues/13) Bad XML encoding of OGC BBOX Expression
* [#19](https://github.com/eblondel/ows4R/issues/19) mapping FeatureType datatypes fails with case sensitive datatypes (support to [#17](https://github.com/eblondel/ows4R/issues/17))

**Enhancements**

* [#16](https://github.com/eblondel/ows4R/issues/16) Add function to reload client capabilities
* [#18](https://github.com/eblondel/ows4R/issues/18) Handle specific CRS wildcard EPSG:404000
* [#20](https://github.com/eblondel/ows4R/issues/20) WFS FeatureTypeElement support xs/xsd types & elements restrictions (support to [#17](https://github.com/eblondel/ows4R/issues/17))
* [#21](https://github.com/eblondel/ows4R/issues/21) Test insertion / update of multi-lingual metadata records


**New Features**

_No new features at now_

## **_0.1-0_** | [![CRAN_Status_Badge](https://img.shields.io/badge/CRAN-published-blue.svg)](https://cran.r-project.org/package=ows4R)

**New features**
* [#8](https://github.com/eblondel/ows4R/issues/8) Allow authentication on OWS Requests
* [#7](https://github.com/eblondel/ows4R/issues/7) Prepare 1st release on CRAN
* [#6](https://github.com/eblondel/ows4R/issues/6) Set up travis-ci build for integration tests / quality assurance
* [#5](https://github.com/eblondel/ows4R/issues/5) OGC Filter Encoding + XML representation
* [#4](https://github.com/eblondel/ows4R/issues/4) OWS (Common Web-Service) OGC - OWS
* [#3](https://github.com/eblondel/ows4R/issues/3) CSW Client, versions ``2.0.2`` (including ``Transaction`` and ``Harvest``), partial support for ``3.0``
* [#2](https://github.com/eblondel/ows4R/issues/2) WFS Client, versions ``1.0.0``, ``1.1.0``, ``2.0.0`` for main operations (``GetCapabilities``, ``DescribeFeatureType``, ``GetFeature``
* [#1](https://github.com/eblondel/ows4R/issues/1) Set-up package structure
