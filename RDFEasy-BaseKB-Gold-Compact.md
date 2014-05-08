# Introduction

This document describes the contents of "RDFEasy BaseKB Gold Compact" with pointers to usage information.

# What's in the Box?

RDFEasy BaseKB Gold Compact consists of

1. Ubuntu Linux
2. OpenLink Virtuoso Open Source Edition
3. A collection of shell scripts for automation
4. A database (:BaseKB) containing information from Freebase
5. facts from :SubjectiveEye that assign subjective importance to topics in :BaseKB

[RDFEasy](/wiki/) is the name of the packaging technology.

[:BaseKB](http://basekb.com/) is a cleaned and purified extract of Freebase.

[:BaseKB Gold](http://basekb.com/gold/) is :BaseKB captured at a specific moment in time.

The [Compact]([/wiki/Compact]) edition is a subset of facts from Freebase that maximizes performance

# How to get it

This product is packaged as ami-18ca2970.  (TBC:  How exactly to get it on the marketplace,  pricing,  and instance selection should be mentioned.)

# Getting Started

Once the system is initialized (this may take 10-20 minutes after boot) you can run SPARQL queries against the data with the included OpenLink Virtuoso 7 Open Source Edition database.  [See here](https://github.com/paulhoule/RDFeasy/wiki/Basic-Usage) for more details.