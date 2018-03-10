# Note( note )

Handles the creation and manipulation of Western music notes.

# Constructor

### new Note( note )

Sets the note from a string. Case insensitive.

**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | Case insensitive note string such as C, Ab and G#. |


> **Line:** Note.js, line 12



# Methods

[](#getFlat)
### getFlat(  ) &rarr; {string}

Returns the flat representation of the note.

**Returns:**

The flat note.





> **Line:** Note.js, line 88



### getSharp(  ) &rarr; {string}

Returns the sharp representation of the note.

**Returns:**

The sharp note.





> **Line:** Note.js, line 98



### getTransposition( halfSteps ) &rarr; {Note}

Gets a new Note transposed to the specificed half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

**Returns:**

If the current note is flat, it will return a flat note,
else sharp is returned.



**Params:**

| name | type | description |
| --- | --- | --- |
| halfSteps | int | The amount of half steps. Negative numbers transpose down, positives transpose up. |


> **Line:** Note.js, line 119



### isFlat(  ) &rarr; {Boolean}

Returns true if note is flat.

**Returns:**

True if the note is flat.





> **Line:** Note.js, line 70



### isNatural(  ) &rarr; {boolean}

Returns true if the note is natural, ie it has no sharps or flats.

**Returns:**

true if no sharps or flats, else false.





> **Line:** Note.js, line 108



### isSharp(  ) &rarr; {Boolean}

Returns true if the note is sharp.

**Returns:**

True if the note is sharp.





> **Line:** Note.js, line 62



### isValid( note ) &rarr; {boolean}

Checks if a note is valid. Case sensitive.

**Returns:**

True if the note is valid, else false.



**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | String representation of a note, such as C, Ab and G#. |


> **Line:** Note.js, line 80



### setNote( note )

Sets the note from a string. Case insensitive.



**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | Case insensitive note string such as C, Ab and G#. |


> **Line:** Note.js, line 45



### toString(  ) &rarr; {String}

Converst the Note to its string.

**Returns:**

The note string.





> **Line:** Note.js, line 152



### transpose( halfSteps ) &rarr; {Note}

Transposes the current note to the specified half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

**Returns:**

Returns self.



**Params:**

| name | type | description |
| --- | --- | --- |
| halfSteps | integer | The amount of half steps. Negative numbers transpose down, positives transpose up. |


> **Line:** Note.js, line 142



