# What's in the Box?

RDFEasy BaseKB Gold Ulimate consists of

1. Ubuntu Linux 14.04LTS
2. OpenLink Virtuoso Open Source Edition 7.2.1
3. A collection of shell scripts for automation
4. A database (:BaseKB) containing information from Freebase
5. facts from :SubjectiveEye that assign subjective importance to topics in :BaseKB

[RDFEasy](/wiki/) is the name of the packaging technology.

[:BaseKB](http://basekb.com/) is a cleaned and purified extract of Freebase.

[:BaseKB Gold](http://basekb.com/gold/) is :BaseKB captured at a specific moment in time;  :BaseKB Gold Ultimate is based on the last Freebase dump of April 19, 2015.

# How to get it

This product is on the [AWS Marketplace](https://aws.amazon.com/marketplace/pp/B00KDO5IFA) and,  if you have an AWS account,  it can be provisioned with a single click.  Inclusive of hardware and software, this product costs 0.45 cents an hour for the minimum configuration.

# Getting Started

Once the system is initialized (this may take 10-20 minutes after boot) you can run SPARQL queries against the data with the included OpenLink Virtuoso 7 Open Source Edition database.  [See here](https://github.com/paulhoule/RDFeasy/wiki/Basic-Usage) for more details.

# Legal

Users of this AMI are bound to the [End User License Agreement](wiki/EULA)

This AMI is based an the Ubuntu 15.04 AMI supplied by Amazon Web Services;  components of Ubuntu are under the GNU Public License and other open source software licenses.  Virtuoso Open Source Edition is 
Copyright (C) 1998-2015 OpenLink Software licensed under the GNU Public License.  RDFEasy is Copyright (C) 2014 Ontology2 licensed under the MIT License.

:BaseKB data is Copyright (C) 2015 Ontology2 and is available under a CC-BY/US License. :BaseKB contains data from [http://freebase.com/](Freebase.)

:SubjectiveEye data is Copyright (C) 2014 Ontology2 and is available under CC-BY-SA/US.  :SubjectiveEye contains data from [Wikimedia Foundation usage logs](http://dumps.wikimedia.org/other/pagecounts-raw/).
