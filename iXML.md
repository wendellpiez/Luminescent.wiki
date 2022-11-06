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
