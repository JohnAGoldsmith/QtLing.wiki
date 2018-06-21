June 21, 2018
I am going to refactorize the two major functions of crab_2, so that their principal output is a list of parses of words, and then the creation of signatures is passed to the function in crab_1 which creates signatures, currently called "assign suffixes to stems" -- it should probably be renamed something like "from_parses_to_signatures_and_affix_collections."
