# KroneckerBio Inputs Spec

Incomplete draft. Makes some basic definitions and 1st draft of custom kroneckerbio input file format. Still needs more on analytic models and what goes into function signatures.

Spec given in Extended Backus-Naur Form (EBNF) as specified in [ISO/IEC 14977](http://standards.iso.org/ittf/PubliclyAvailableStandards/s026153_ISO_IEC_14977_1996(E).zip), slightly modified for easier display in Markdown.

In this document, the actual EBNF rules are indented 4 spaces (to be formatted as code blocks) and end in a semicolon. Everything else is a comment, and not official.

## EBNF Reference (partial/whatever's useful)

  * ``|``   alternative
  * ``()``  grouping
  * ``[]``  option (zero or one time)
  * ``{}``  repetition (zero or any number of times)
  * ``,``   concatenation
  * ``-``   exclude
  * ``"" or ''`` encloses terminal
  * ``? ... ?`` is an arbitrary extension 

## General

These nonterminals are used throughout kroneckerbio.

### Numbers and Letters

    digit = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
    digits  = digit, { digit } ;
    sign = "+" | "-" ;
    integer = [ sign ], digits ;
    exponent  = ( "e" | "E" ), integer ;
    float = [ sign ], { digit }, ".", digits, [ exponent ]  
          | [ sign ], digits, [ ".", { digit } ], exponent ; 
    
    upper = "A" | "B" | "C" | "D" | "E" | "F" | "G"
          | "H" | "I" | "J" | "K" | "L" | "M" | "N"
          | "O" | "P" | "Q" | "R" | "S" | "T" | "U"
          | "V" | "W" | "X" | "Y" | "Z" ;
    lower = "a" | "b" | "c" | "d" | "e" | "f" | "g"
          | "h" | "i" | "j" | "k" | "l" | "m" | "n"
          | "o" | "p" | "q" | "r" | "s" | "t" | "u"
          | "v" | "w" | "x" | "y" | "z" ;
    letter = upper | lower ;

### Mathematical Expressions

Analytic models and some other stuff require arbitrary mathematical expressions (that are supported by Matlab/Symbolic Toolbox/Mupad).TODO: All that's just represented by an extension here, but can make this more useful.

    math = ? Arbitrary mathematical expression according to something ?

### Identifiers

These are valid Matlab identifiers (variable names) that various parts of models need to be renamed to to enable symbolic manipulation capabilities when building models.

    ident = letter, { letter | digit | "_" } ;
  
The names of various components in models (i.e., species, parameters, etc.) can either be valid identifiers or double-quoted strings containing the following symbols. Note that the double-quote character '"' is disallowed, as it the dot "." because they have special significance in kroneckerbio. Note that the literal space character " " is allowed here, but general whitespace like tabs isn't.
  
    symbol = "[" | "]" | "{" | "}" | "(" | ")" | "<" | ">"
           | "'" | "=" | "|" | "," | ";" | ":" | "!" | "@"
           | "#" | "$" | "%" | "^" | "*" | "`" | "~" | "_"
           | "+" | "-" | "*" | "/" | "\" | " " ;
           
         
TODO: Do we want additional restrictions on symbols (i.e., square brackets) for compatibility with SimBiology? For now, allow them but make a note that converting to SimBiology will either fail or additional conversion code and rules are needed.
Note: General Unicode characters aren't supported at this time. The symbol list may also be incomplete in the context of the current implementation. The symbol list above is just all the stuff on my keyboard. An alternative definition for symbol is

    symbol = ws | char - ( '"' | "." ) ;
  
These are allowed kroneckerbio components. Note that the "valid" and "invalid" names refer to whether the name is a valid Matlab identifier. "invalid" names can contain the symbols above (including starting with an underscore "_").

    component_valid = ident ;
    component_invalid = ( letter | digit | symbol ), {letter | digit | symbol } ;
    component = component_valid | component_invalid ;
    
    compartment = component ;
    species_short = component ;
    species_long = compartment, ".", species_short ;

TODO: more here
    
Quoted versions of each component are needed when the component appears in some longer string. Note: components with invalid characters may appear unquoted in fields where it is the sole identifier.
    
    component_quoted = '"', component '"' ;
    
The component_string is the representation of a component in a string - optionally quoted if it's a valid Matlab identifier and required to be quoted if it's not.
    
    component_string = component_valid | component_quoted ; 
    
## KroneckerBio Input File Format

The custom one that David Hagen wrote for expressing mass action models in a compact, human-readable notation. This spec is an idealized version of it, and probably isn't fully implemented in the current code.

Note, the component headers are case-insensitive in the current parser, but the spec below is case-sensitive. TODO: reconcile this, by either specifying that component headers are case-sensitive, or add/modify the rules below to make them case-insensitive.

In the current parser, comment handling is pretty sketchy. It doesn't work consistently with comments that start in the middle of lines. See issue #6.

Note: This file format is currently missing important metadata, especially some kind of version string/number. 

### General

    ws = ? white space characters excluding eol characters ? ;
    char = ? all visible characters (excluding whitespace) ? ;
    
    eol = ? end of line sequence ? ;
    eof = ? end of file ?

Note: Newlines are significant, with each line being a "statement". So ws and eol are separate.
Note: ws also refers to multiple whitespace characters
Note: eof should probably also behave like an eol (allows file to not need a final blank line)
    
A comment starts with a hash "#" and goes to the end of the line. These don't affect the built model. Note: is the 0 or more whitespaces in front appropriate here, or should that follow the preceding thing?
    
    comment = {ws}, "#", { char | ws } ;
  
### Overall Input File

The overall file is comprised of component blocks and comments/blank lines not in blocks.

    kbinput = { compartment_block 
              | state_block 
              | input_block 
              | output_block 
              | parameter_block 
              | reaction_block
              | comment
              | eol }, eof

Note: Settling for not checking that all required sections are present (such as having a seeds section when states define their initial amounts in terms of seeds) in this spec.
TODO: Make this more useful.

### Compartments

The model name is given in the compartment header. It can be an arbitrary quoted string or empty. Note: if it's a quoted string, leading and trailing whitespace is trimmed off by the parser.
                       
    compartment_block = compartment_header, compartment_content ;
    compartment_header = "%", { ws }, "Compartments", ws, model_name, [ comment ], eol ;
    compartment_content = { compartment_line | ( [ comment ], eol ) } ;
    compartment_line = component_string, ws, dimension, ws, float, [ comment ], eol ;
    
    model_name = component_string | "" ;
    dimension = { "0" | "1" | "2" | "3" } ;
    
Note: Currently, the parser doesn't accept compartment names with invalid characters, even if it's been quoted. The expected behavior should be to accept them. This spec accepts them, and we need to fix the parser.

### States

There can be multiple states blocks, each corresponding to one compartment.

    state_block = state_header, state_content ;
    state_header = "%", { ws }, "States", ws, component_string, [ comment ], eol ;
    state_content = { state_line | ( [ comment ], eol ) } ;
    state_line = component_string, ws, ( float | linear_combo ), [ comment ], eol ;
    
The initial amount of a state can be a float or a linear combination of seeds (for the mass action models in this file format). The default coefficient, if none is specified, is 1. Note that no whitespace is allowed in this expression, as that would cause it to be interpreted as another entry. The different terms are separated by commas.

    linear_combo = linear_term, { ",", linear_term } ;
    linear_term = component_string, [ "=", float ] ;
    
### Inputs

Just the default value of the input is specified here. There can be multiple inputs blocks, each corresponding to one compartment.

    input_block = input_header, input_content ;
    input_header = "%", { ws }, "Inputs", ws, component_string, [ comment ], eol ;
    input_content = { input_line | ( [ comment ], eol ) } ;
    input_line = component_string, ws, float, [ comment ], eol ;
    
### Outputs

Outputs are linear combos of states and inputs

    output_block = output_header, output_content ;
    output_header = "%", { ws }, "Outputs", [ comment ], eol ;
    output_content = { output_line | ( [ comment ], eol ) } ;
    output_line = component_string, ws, linear_combo, [ comment ], eol ;

### Parameters

    parameter_block = parameter_header, parameter_content ;
    parameter_header = "%", { ws }, "Parameters", [ comment ], eol ;
    parameter_content = { parameter_line | ( [ comment ], eol ) } ;
    parameter_line = component_string, ws, float, [ comment ], eol ;

### Reactions

Up to 2nd order mass action reactions can be specified (also limited to 2 products).

    reaction_block = reaction_header, reaction_content ;
    reaction_header = "%", { ws }, ws, component_string, [ comment ], eol ;
    reaction_content = { reaction_line | ( [ comment ], eol ) } ;
    reaction_line = reaction_string, ws, reaction_string, ws
                  , reaction_string, ws, reaction_string, ws
                  , component_string, ws, reaction_string, ws
                  , [ parameter_mod, ws ], [ ( parameter_mod | reaction_null ), ws ]
                  , [ comment ], eol ;

Insert a 0 to indicate a skipped field in a reaction

    reaction_null = "0" ;
    reaction_string = component_string | reaction_null ;
    
For some reason, arbitrary arithmetic seems to be supported to modify a parameter. Note that no whitespace is allowed here.
    
    mathnws = math - ws ;
    parameter_mod = component_string, [ "=", mathnws ] ;

## TODO
- Need to decide how "KroneckerBio" is expressed. I'm personally in favor of "kroneckerbio" (all lowercase) for all uses, but others may want to use capitalization to make it more distinctive, and to make titles and beginnings of sentences more consistent with English.
- Note where parts of this overlap with SBML
- More formal references for arbitrary mathematical expressions
- See whether we want to keep this document in Markdown, or use the standard notation in LaTeX, or something else.
- What about Unicode identifier support? I say no for now.
