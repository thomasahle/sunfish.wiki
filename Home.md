# Sunfish

Sunfish is a a simple open source chess engine under the GPL written by Thomas Dybdahl Ahle in Python for didactic purposes, inspired by Harm Geert Muller's [Micro-Max](https://www.chessprogramming.org/Micro-Max) and other engines [[1]](https://www.reddit.com/r/programming/comments/1xmj1a/sunfish_a_111_line_chess_engine_in_python/). Without the code lines of the [piece-square tables](https://www.chessprogramming.org/Piece-Square_Tables) and its simple [command line interface](https://www.chessprogramming.org/CLI), it takes up just 111 lines of code.

# Description
Sunfish applies MTD-bi[[2]](www.mimuw.edu.pl/%7Eawojna/SID/referaty/MTD-f.pdf), the binary search version of [MTD(f)](https://www.chessprogramming.org/MTD(f)), also known as [NegaC*](https://www.chessprogramming.org/NegaC*) as proposed by Jean-Christophe Weill in 1990, which is based on [C*](https://www.chessprogramming.org/NegaC*), introduced by Kevin Coplan in 1981 at [Advances in Computer Chess 3](https://www.chessprogramming.org/Advances_in_Computer_Chess_3).
MTD-bi is embedded inside an [iterative deepening](https://www.chessprogramming.org/Iterative_Deepening) framework.

Its [fail-soft](https://www.chessprogramming.org/Fail-Soft) [scout](https://www.chessprogramming.org/Scout) originally lacked the [quiescence search](https://www.chessprogramming.org/Quiescence_Search), which made it blunder pretty badly in some positions [[3]](http://www.talkchess.com/forum3/viewtopic.php?t=51430&start=7), but a version of this was later added [[4]](http://www.talkchess.com/forum3/viewtopic.php?t=51430&start=20). The rudimentary [evaluation](https://www.chessprogramming.org/Evaluation) considers [point values ](https://www.chessprogramming.org/Point_Value) and [piece-square tables](https://www.chessprogramming.org/Piece-Square_Tables) - an aggregated [score](https://www.chessprogramming.org/Score) is [incrementally updated](https://www.chessprogramming.org/Incremental_Updates) during [make move](https://www.chessprogramming.org/Make_Move).

# Etymology
Sunfish is named after the [Pygmy Sunfish](https://en.wikipedia.org/wiki/Pygmy_sunfish), which is among the very few fish to start with the letters 'Py', and refers other famous fish engines such as Stockfish and Rybka

# Postings
* [Sunfish – A 111 line Chess Engine in Python](https://www.reddit.com/r/programming/comments/1xmj1a/sunfish_a_111_line_chess_engine_in_python/) by Thomas Dybdahl Ahle, reddit, February 16, 2014
* [SUNFISH - a new chess engine written in Python!](http://www.talkchess.com/forum/viewtopic.php?t=51430) by Ruxy Sylwyka, [CCC](https://www.chessprogramming.org/CCC), February 27, 2014
* [New version of Sunfish](http://www.talkchess.com/forum/viewtopic.php?t=61182) by Thomas Dybdahl Ahle, [CCC](https://www.chessprogramming.org/CCC), August 20, 2016
* [Sunfish (Python Engine)](http://www.talkchess.com/forum/viewtopic.php?t=66216) by Norbert Raimund Leisner, [CCC](https://www.chessprogramming.org/CCC), January 02, 2018
