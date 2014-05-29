I ran the following test query against the DBpedia Experience

```
sparql 

prefix : <http://dbpedia.org/resource/>

select ?s count(*) {
   :Deadpool ?p ?o .
   ?s ?p ?o . 
} group by ?s
  order by desc(count(*))
  limit 25;
```

and got the following result

```
http://dbpedia.org/resource/Deadpool                                              301
http://dbpedia.org/resource/Sabretooth_(comics)                                   75
http://dbpedia.org/resource/Cable_(comics)                                        71
http://dbpedia.org/resource/Wolverine_(comics)                                    69
http://dbpedia.org/resource/Luke_Cage                                             58
http://dbpedia.org/resource/Psylocke                                              57
http://dbpedia.org/resource/Mystique_(comics)                                     54
http://dbpedia.org/resource/Black_Widow_(Natalia_Romanova)                        54
http://dbpedia.org/resource/Juggernaut_(comics)                                   54
http://dbpedia.org/resource/Warren_Worthington_III                                51
http://dbpedia.org/resource/Lady_Deathstrike                                      51
http://dbpedia.org/resource/Domino_(comics)                                       51
http://dbpedia.org/resource/Taskmaster                                            50
http://dbpedia.org/resource/Iceman_(comics)                                       49
http://dbpedia.org/resource/She-Hulk                                              49
http://dbpedia.org/resource/Elektra_(comics)                                      49
http://dbpedia.org/resource/Emma_Frost                                            49
http://dbpedia.org/resource/Beast_(comics)                                        49
http://dbpedia.org/resource/Blob_(comics)                                         49
http://dbpedia.org/resource/Moon_Knight                                           49
http://dbpedia.org/resource/Doctor_Doom                                           48
http://dbpedia.org/resource/Iron_Fist_(comics)                                    48
http://dbpedia.org/resource/Black_Panther_(comics)                                47
http://dbpedia.org/resource/Cyclops_(comics)                                      46
http://dbpedia.org/resource/Nightcrawler_(comics)                                 46
```

Note you mainly get Marvel characters,  despite the fact that Deadpool has analogues in the D.C. universe such as Deathstroke and Ambush Bug.  I think this is because of high linkage between concepts in the Marvel Universe,  that is,  they have fought the same enemies,  only Marvel characters could be involved with Adamantium and such.

Ths query is a good one to benchmark too.  With an `r3.large` and from a cold start that query took 253s to run against EBS and 27s sec against the SSD after initialization.  (Not quite as cold as a start) and the same query takes about 17s to run if we run it over and over again.

Generally you get satisfying results if you replace `:Deadpool` with anything else.  Timing is similar if you run these queries against the DBpedia public endpoint,  but note that the public endpoint doesn't contain the page links,  which make a big difference in this calculation.