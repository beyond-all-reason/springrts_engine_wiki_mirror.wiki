# loop scripts

  -
    this loop make thing repetably from a counter or a condition or
    forever with possible exit

## condition are checked by :

<code><big>

  -

      -
        \==
        \>
        \<
        \=\>
        \<=
        \~=

</big></code>

  -

## values can be :

  -
    <big>bool</big>(booleans):

<code>

  -

      -
        true
        false

</code>

  -
    <big>empty</big>(nothing):

<code>

  -

      -
        nil

</code>

  -
    <big>string</big>(text):

<code>

  -

      -
        "abc123"

</code>

  -
    <big>INT</big> (numders):

<code>

  -

      -
        123

</code>

  -
    <big>FLOAT</big>(number with decimal):

<code>

  -

      -
        0.5555

</code>

  -
    <big>variables</big>(data storage):

<code>

  -

      -
        test1

</code>

  -

## condition are:

  - if then elseif then else end

<code>

  -
    if condition_is_true then something elseif
    another_condition_is_true then anotherthing else default_thing
    end

</code>

  -
    exemple:

`local a=0 b=10 c=100` `if` `a=1` `then` `a=a+1` `elseif` `a>0 and a~=1
and b<c` `then b=b+1` `else` `a=0 b=0` `end`

  -

## the basic loop are :

  -

<!-- end list -->

  - repeat until

`repetat something until condition_is_true`

  -
    exemple:

`local a=0` `repeat` `a=a+1` `Spring.Echo(a)` `until a==10`

  -

<!-- end list -->

  - while do end

<code>

  -
    while condition_is_true do something end

</code>

  -
    exemple:

`local a=0 b=1` `while` `(a~=10` `and` `b<999)` `or` `a<10` `do`
`Spring.Echo(a)` `a=a+1` `end`

  -

## forever loop

  -
    just use a condition always true
    as:

`local a=1` `repeat` `a=a+1` `until` `a==0` `local a=1` `while` `true`
`do` `a=a+1` `end`

<code>

</code>

  - [SpringRtsTutorialAnimDef](SpringRtsTutorialAnimDef "wikilink")
    return to the list of animDef exemples

[Category:Emmanuel](Category:Emmanuel "wikilink")