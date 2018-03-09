## Note( note )

Sets the note from a string. Case insensitive.

## Constructor

### new Note( note )

Sets the note from a string. Case insensitive.

**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | Case insensitive note string such as C, Ab and G#. |


## Methods

** getFlat(  ) **

Returns the flat representation of the note.

** getSharp(  ) **

Returns the sharp representation of the note.

** getTransposition( halfSteps ) **

Gets a new Note transposed to the specificed half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

** isFlat(  ) **

Returns true if note is flat.

** isNatural(  ) **

Returns true if the note is natural, ie it has no sharps or flats.

** isSharp(  ) **

Returns true if the note is sharp.

** isValid( note ) **

Checks if a note is valid. Case sensitive.

** setNote( note ) **

Sets the note from a string. Case insensitive.

** toString(  ) **

Converst the Note to its string.

** transpose( halfSteps ) **

Transposes the current note to the specified half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

