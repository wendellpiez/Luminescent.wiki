# Invisible XML

A reduced LMNL "sawtooth" syntax, in iXML:

```
       LMNL: (tag, text?)*, tag.
       -tag: (start | end | empty).
      start: -"[", name?, id?, ws?, annotation*, ws?, -"}". 
        end: -"{", name?, id?, ws?, annotation*, -"]". 
      empty: -"[", name?, id?, ws?, annotation*, -"]". 
      @name: -namechar+.
  -namechar: ["a"-"z"; "A"-"Z"; "."; "_"; "-"; ":"].
        @id: -"#", (["0"-"9"]; namechar)+. 
 annotation: -"[", name?, -"}", -text?, ae. 
        -ae: -"{]". 
       text: char+. 
      -char: ("\["; "\{"; ~["[";"{"]). { escapes for open delimiters }
        -ws: (" "|-#9|-#d|-#a)+.       { SPACE TAB CR LF }
```

See https://johnlumley.github.io/jwiXML.xhtml for an iXML workspace.

## Restrictions

The text to be parsed must start with a tag (start, end or empty) or a parse error is returned.

A number of issues must be intercepted at the next level (see below) - this grammar produces only the rough inputs for deriving a LMNL model from the input text, as marked up.

## Limitations

Emits a format capable of casting into a range model, but it doesn't capture all of LMNL. In particular:

- no support for structured annotations, only flat 'values' as annotations
- only abbreviated annotation syntax is supported
- name characters are limited to A-Za-z
- item objects, processing instructions, comments, LMNL declaration and namespaces are not supported
- ambiguities related to tag ordering are prevented by forbidding tag-only overlap

To be supported (in the LMNL model):

- overlapping ranges
- arbitrary range (type) names including declarative names
- empty ranges
- anonymous ranges and annotations
- 'self' overlap ("sibling rivalry")

## (semi) LMNL tagging in operation

### LMNL syntax well-formedness

Follows the grammar, delivers a parse

### LMNL well tagged - having 'tag integrity'

- is well-formed
- tagging all lines up, with no mismatches or missing tags
- adjoining tagging is given in the order *end*, *empty*, *start*

Note that because well-formed, even LMNL syntax that is not well tagged can be rendered for display (to show errors)

### *Valid* LMNL

LMNL is valid when it conforms to a schema - rules such as

- which tags (range names or range type names) are permitted
- which annotations are recognized for which tags;
- cardinality constraints for ranges and their annotations
- nesting/overlap constraints - what is and is not permitted to overlap
- datatype restrictions (lexical and semantic) over annotations
