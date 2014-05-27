# Introduction

The infovore framework divides Freebase into several [Horizontal Subdivisons](https://github.com/paulhoule/infovore/wiki/Horizontal-Divisions-of-Freebase).  Some of these divisions contain the same data expressed in different ways:  for instance the `key` and the `keyNs` divisions express the same information in two different ways,  as do the `label` and `name` divisions.  

The complete edition of :BaseKB contains all statements from Freebase that we consider valid and useful.

# Included data

The complete edition contains the following divisions of Freebase

```
a                     facts of the nature ":a rdf:type :b"
key                   freebase keys expressed as /-separated paths 
                         (ex. "/wikipedia/en/Wall_of_Voodoo")
label                 names for things specified as rdfs:label
links                 links between concepts in Freebase
literals              literal facts about Freebase concepts
description           full text descriptions of topics
dotdot                materialized property paths that pass through CVTs (now empty)
keyNs                 the Freebase key structure expressed as a directed acyclic graph
name                  label information expressed with Freebase-specific vocabulary
text                  additional descriptive text
webpages              links to outside web pages

notability            a graph connected with notable types
notableForPredicate   a second graph connected with notable types
```

The parts loaded are specified by this shell script

[https://github.com/paulhoule/RDFeasy/blob/master/bin/schedule_large_load](https://github.com/paulhoule/RDFeasy/blob/master/bin/schedule_large_load)

This product also contains [:Subjective Eye 3D for :BaseKB.](https://github.com/paulhoule/telepath/wiki/SubjectiveEye3D)  (See [more information](http://basekb.com/subjectiveEye/)).

# Copyright 

Note that :BaseKB is under a Creative Commons Attribution License,  whereas :SubjectiveEye is under a Share-Alike License.  If you wish to exclude share-alike content,  restrict your queries to the following graph:

```
<http://rdf.basekb.com/graph/BaseKB>
```

# Statistics

:BaseKB Gold Complete Edition contains `1,170,911,131` triples and consumes 106GB of storage on the SSD.
