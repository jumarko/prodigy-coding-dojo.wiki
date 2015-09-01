This page is dedicated to the regular coding dojos of Prodigy team.
The Dojos are in chronological order, starting from the oldest one.

## Bowling Game Kata (Java)
  * Created by Uncle Bob: 
    * http://butunclebob.com/ArticleS.UncleBob.TheBowlingGameKata
    * [Powerpoint Presentation](http://butunclebob.com/files/downloads/Bowling%20Game%20Kata.ppt) - step-by-step tutorial
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/tree/master/BowlingGameDojo/src)


## Fun Sort Dojo aka "Schwartz transformation" (Java 7, Java 8, Clojure)
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/tree/master/FunSortDojo/src) - former version in Java 7, now in Java 8
  * [Clojure source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/FunSortDojo/src/main/clojure/fun_sort.clj)


## Clojure Introduction & Clojure Koans
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/tree/master/clojure-koans/src/koans)
  * Introduction to language (LISP & Clojure)
    * S-expressions (symbolic expression) - Shkodran's grammar :)
      * ```S-expr := Comp | Atom```
      * ```Comp   := (S-expr) | [S-expr] | {S-expr S-expr} | #{S-expr}``` - Examples: ```'(1 2 3)``` (list), ```[1 2 3]``` (vector), ```{:name Bryan :age 33}``` (map), ```#{1 2 3}``` (set)
      * ```Atom := Keyword | Symbol | Number``` - Examples: ```:test-keyword```, ```test-symbol```, ```1.23```
    * Boolean - false (false & nil), true (everything else)
    * Clojure equality
      * = (like java equals but works for nill, numbers & collections in type-independent manner)
      * [clojure documentation](https://clojuredocs.org/clojure.core/=)
    * Sequences - common functions like first, rest, cons, conj, peek, pop (cons and conj works differently on lists and vectors)
  * Leiningen
    * Maven++ for Clojure (built on top of Maven)
    * Separate application - check leiningen.org for installation instructions
  * [Clojure Koans](http://clojurekoans.com/)
    * [source code](https://github.com/jumarko/prodigy-coding-dojo/tree/master/clojure-koans/src/koans)
    * Forked from [github](https://github.com/functional-koans/clojure-koans)
    * ```lein koan run``` starts koans in "interactive mode", and print any test failures. If you edit the corresponding clojure source file, the tests are automatically re-evaluated.
    * You can use vim ([clojure plugin](https://github.com/guns/vim-clojure-static)) or IntelliJ IDEA (with [cursive plugin](https://cursiveclojure.com/userguide/)) for source files editing.


## "Head and Tail" dojo
  * For sequence ```S``` count the number of subsequent pairs of ```:h``` elements. 
     For example for sequence ```[:t :h :h :h :t :h :h]``` the result is ```3```.
  * project skeleton taken from clojure koans -> you can run the "interactive tests" via ```lein koan run```
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/HeadAndTailDojo/src/koans/01_head-tail.clj)
    * [recursive solution](https://github.com/jumarko/prodigy-coding-dojo/blob/master/HeadAndTailDojo/src/koans/01_head-tail.clj#L26)
    * [solution leveraging the ```reduce``` function](https://github.com/jumarko/prodigy-coding-dojo/blob/master/HeadAndTailDojo/src/koans/01_head-tail.clj#L16)


## Word Wrap Dojo
  * Write a function named ```wrap``` that takes two arguments, a string, and a column number.
    The function returns the string, but with line breaks inserted at just the right places to make sure that no line is longer than the column number.
    You try to break lines at word boundaries.
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/WordWrapDojo/src/main/java/Wrapper.java)
  * [reference solution](http://thecleancoder.blogspot.cz/2010/10/craftsman-62-dark-path.html)


## Prime Factors Dojo
  * Write a class named “PrimeFactors” that has one static method: generate.
The generate method takes an integer argument and returns a List<Integer>.  That list contains the prime factors in numerical sequence.
  * [source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/PrimeFactorsDojo/src/main/java/primefactors/PrimeFactors.java)
  * [reference solution](http://butunclebob.com/ArticleS.UncleBob.ThePrimeFactorsKata)


## Knapsack Dojo
  * Write an algorithm to solve [Knapsack problem](http://en.wikipedia.org/wiki/Knapsack_problem)
  * [Greedy algorithm implementation](https://github.com/jumarko/prodigy-coding-dojo/blob/master/KnapsackDojo/src/main/java/com/gooddata/knapsack/GreedyKnapsack.java)
  * [Genetic algorithm implementation](https://github.com/jumarko/prodigy-coding-dojo/blob/master/KnapsackDojo/src/main/java/com/gooddata/knapsack/GeneticKnapsack.java)



## String Calculator Dojo
* Create a simple string calculator with method ```int add(String numbers)``` which produces the sum of numbers separated by given separator. More info at http://osherove.com/tdd-kata-1/
* [StringCalculator source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/StringCalculatorDojo/src/main/java/StringCalculator.java)


## Game of Life Dojo
* Calculate a next generation of [Conway's Game of Life](http://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) given any starting configuration (first generation)
* [GameOfLife java source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/game-of-life-java/src/main/java/GameOfLife.java)
* __Clojure__: 
  * [our solution](https://github.com/jumarko/prodigy-coding-dojo/blob/master/game-of-life/src/game_of_life/core.clj)
  * [reference solution](http://blog.kolman.cz/2015/01/game-of-life-v-clojure.html)


## Data Munging dojo
* http://codekata.com/kata/kata04-data-munging/
* Part I - [smallest spread](https://github.com/jumarko/prodigy-coding-dojo/blob/master/DataMungingDojo/src/main/java/Temperature.java#L23)


## Spring XD - analytics dashboard (twitter)
* [analytics-dashboard module](https://github.com/jumarko/prodigy-coding-dojo/tree/master/analytics-dashboard)
  * detailed info in README.md, useful links in [resources](https://github.com/jumarko/prodigy-coding-dojo/blob/master/analytics-dashboard/README.md#resources) section
* copied from [spring-xd-samples](https://github.com/spring-projects/spring-xd-samples)

## React JS - Getting Started & Concepts
* https://scotch.io/tutorials/learning-react-getting-started-and-concepts
  * Don't forget to download [latest starter kit](https://facebook.github.io/react/downloads/react-0.13.3.zip) - otherwise you'll get an error that React.render function doesn't exist
* [source code](https://github.com/jumarko/prodigy-coding-dojo/blob/master/reactjs-getting-started-and-concepts/index.html)
* React resources
  * http://www.quora.com/Where-can-I-find-the-best-React-js-tutorial-PDF
  * http://spyrestudios.com/the-only-react-js-tutorials-and-resources-youll-need/
  * https://zapier.com/engineering/react-js-tutorial-guide-gotchas/

## Spring XD - GoodData 
* [spring-xd gooddata module](https://github.com/jumarko/prodigy-coding-dojo/tree/master/spring-xd-gooddata)