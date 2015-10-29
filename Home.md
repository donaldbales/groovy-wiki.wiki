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
* { \<parameter1\>, \<parameter2\>, ... -> // code starts after the rocket }

## The Truth
`groovy:000> if (anUndefinedVariable) { "true" } else { "false" }`

`ERROR groovy.lang.MissingPropertyException:`
`No such property: anUndefinedVariable for class: groovysh_evaluate`

        `at groovysh_evaluate.run (groovysh_evaluate:2)`

        `...`

`groovy:000> if (null) { "true" } else { "false" }`

`===> false`

`groovy:000> aNullVariable = null`

`===> null`

`groovy:000> if (aNullVariable) { "true" } else { "false" }`

`===> false`

`groovy:000> if (true) { "true" } else { "false" }`

`===> true`

`groovy:000> if (false) { "true" } else { "false" }`

`===> false`

`groovy:000> anEmptyString = ""`

`===> `

`groovy:000> if (anEmptyString) { "true" } else { "false" }`

`===> false`

`groovy:000> aString ="x"`

`===> x`

`groovy:000> if (aString) { "true" } else { "false" }`

`===> true`

`groovy:000> anEmptyList = [ ]`

`===> []`

`groovy:000> if (anEmptyList) { "true" } else { "false" }`

`===> false`

`groovy:000> aList = ["x"]`

`===> [x]`

`groovy:000> if (aList) { "true" } else { "false" }`

`===> true`

`groovy:000> anEmptyMap = [ : ] `

`===> {}`

`groovy:000> if (anEmptyMap) { "true" } else { "false" }`

`===> false`

`groovy:000> aMap = ["x": "ex"]`

`===> {x=ex}`

`groovy:000> if (aMap) { "true" } else { "false" }`

`===> true`

`groovy:000> if (-1) { "true" } else { "false" }`

`===> true`

`groovy:000> if (0) { "true" } else { "false" }`

`===> false`

`groovy:000> if (1) { "true" } else { "false" }`

`===> true`

