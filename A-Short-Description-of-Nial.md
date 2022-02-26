# Nial

The design of Nial borrows from Lisp and Functional programming and combines
that with a data model of nested arrays. 

This doc is intended to give a quick introduction to Nial and to complement the online Nial dictionary.

## Array Data Model

Arrays have type, dimension/valence, and shape. 

- Dimension 0 objects are called scalars
- Dimension 1 are called lists/vectors
- Higher dimension arrays are just called arrays.

The available data types of array elements are 

- boolean: l (true), o (false), lol (packed array of 3 bools)
- integer: 123, -456 (64 or 32 bits depending on implementation) 
- real: 3.14159, 2.34e10 (64 bit double) 
- character: \`a, \`|, char 10 (8 bit)
- phrase: "abc, "_123 (symbol)
- fault: ?no_way, ??way  (exceptions)
- array: [1,2,3,4], 1 2 3 4 (strand form), [1, "abc, 3 4 5, [5.33]], 3 4 5 reshape tell 60 (a 3 dimensional array with 60 elements)

Homogeneous arrays of type boolean, integer, real, and character are packed for efficiency.

Vectors of chars can be called strings.

In Nial there is only one empty array.


## Scope

Nial has a global scope as well nested local scopes. Every identifier
in Nial exists within a scope and has a role (related to parsing) and a behaviour (related 
to evaluation)

The role of an identifier, once established, can not be changed within a scope 
but the identifier may be redefined in a nested scope to have a different role. 
Keywords can never be redefined.

The role is one of

- keyword: if, while, repeat, etc (role is fixed across all scopes)
- variable: abc, _def
- expression
- operation (behaviour is function)
- transformer (behaviour is a form of HOF). 

## Assignment and Definition

Assignment is used to give a variable a value or to change it 

    y := 20
    x := 123 + y

the RHS is evaluated in the current environment/scope and that value assigned to the LHS variable. If the variable is undefined at the time it is automatically defined in the current scope. The value of the whole expression is the value of the RHS.

Definition is used to associate an expression, operator, or transformer with an identifier.

    x is 1+y                           expression definition (1+y is evaluated when x is referenced, not at definition time)
    two_times is op x (2*x)            explicit operator definition (op is Nial's lambda)
    hook is tr f g h (f[g,h])          tacit transformer (HOF) definition

For operators and transformers the definition can be explicit or tacit.

## Expressions and Strands

Nial is an expression oriented language and all expressions return a value.

Along with the expression there is the expression sequence (*exp-seq*) which takes the form
of a sequence of expressions separated and optionally terminated by the character
';'. The value of an expression sequence is the value of the last expression 
unless it is terminated by ';' in which case it is the fault *?noexpr*.

Expressions (*exp*) can be broken down into groups

**Primary Expressions**

    var                                  value of a variable   
    named-expr                           evaluation of a named expression
    (exp)                                parenthesised expression
    int, real, bool, char                homogeneous array of one of these types
    [exp,...]                            vector, [] is the null vector and x[1] is a singleton vector
    !exp                                 expression cast
    !opn                                 operation cast

Casts return the Nial internal form (array) of an expression or operator. An expression cast can later be evaluated with the *eval* operator (eval exp-cast) while an operater cast can be applied to arguments by *apply* (opn-cast apply exp).

A sequence of primary expressions separated by spaces of length greater than one is called a strand e.g. 

    1 2 (3*4) pi 

and is identical to the vector 

    [1,2,3*4,pi]

**Operation Application**

    opn x                                operator application
    x := y                               assignment, same as: x gets y
    x opn y                              by convention this is opn[x,y]
    opn strand                           strand is the single arg
    [opn1,opn2,...] exp                  an atlas [opn1 x, opn2 x, ...]

**Control Expressions**

    if exp then esp-seq elseif exp then exp-seq else exp-seq end
    for var with exp do exp-seq end
    while exp do exp-seq end
    repeat exp-seq until exp end
    case exp from const: exp-seq end .. else exp-seq end

**Block Expressions**

Block expressions create a local context and allow for *local* and *nonlocal* variable definitions.

    { local x y; nonlocal u v; exp-seq }
    begin local x..; nonlocal u..; exp-seq end


## Operators and Transformers

Nial operators fall into 4 groups 

- Builtin operators coded in C
- Operators written in Nial using Nial's lambda form
- Vectors of operators called an *atlas*
- Applications of a transformer (a higher order function) to an existing operation

Nial has a large collection of builtin operators and transformers as described in the Nial dictionary.

Operators can be composed, curried and modified by transformers. Since a vector of functions is a function
we can write

    average is /[+,tally]

which is the composition of division with the atlas of addition and element count. 

The Nial version of *lambda/DFN* is *operator* (or more concisely *op*) which takes the form

    op x ((+ x)/tally x) 

## Parsing a Nial Statement
