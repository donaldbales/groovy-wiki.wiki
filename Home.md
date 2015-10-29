# Groovy

## Shebang!

\#!/usr/bin/env groovy

## Imports
Groovy, by default, imports:
* groovy.lang.*
* groovy.util.*
* java.lang.*
* java.util.*
* java.net.*
* java.io.*
* java.math.BigInteger
* java.math.BigDecimal

## Scripts

Groovy is executable if it's:
* A script, for example: <filename>.groovy
* A class with a main() method
* A Runnable
* Groovy test case
* A JUnit test case

## Annotations
* @Immutable

import groovy.transform.Immutable

@Immutable

* @Grab

@Grab('...')

import ...

## GStrings
* $ marks placeholder in double-quotes

## Regular Expressions
* =~/\<pattern\>/

## Lists (arrays)
* list  = [ \<value0\>, \<value1\>, ... ]
* list[0] == \<value1\>
* list[1] == \<value2\>
* list[n] == \<value n\>

## Maps (hashes)
* map  = [ \<key0:\>: \<value0\>, \<key1\>: \<value1\>, ... ]
* map[\<key0\>] == \<value1\>
* map[\<key1\>] == \<value2\>
* map[\<key n\>] == \<value n\>

## Ranges
* \<from\>..\<through\>

## Closure
* { ... }
* { \,\<parameter1\>, \<parameter2\>, ... -> // code starts after the rocket }


