
The parser translates player input into game actions. 

IF games have a storied history and players and authors have expectations regarding what features a parser should have. Here is a list of some of those, I'm sure there will be obvious things I've missed.

# Parser Features 

Approximately in order of presumed importance:


# Implementation notes

This is the words are greedy mechanism, scanning to find next first would be the non-greedy method

# Optimizations

The parser currently aims for functionality not speed. Computers are fast, and the number of objects under consideration small, latency expectations low. However, beyond spot checking for slow points, there are a number of structural optimizations which might help.

* Grouping minimum and maximum number of words
* Sorting alphabetically nodes which search by name. ( ex. inject a SortedWord match which replaces the individual nodes )
* Join related object filters into a tree
* Tables ( or caches ) for quickly determining the status of a word (is plural, is attribute, etc.)
