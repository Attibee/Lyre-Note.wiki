## **Note( note )**

Sets the note from a string. Case insensitive.

## Constructor

### new **Note( note )**

Sets the note from a string. Case insensitive.

**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | Case insensitive note string such as C, Ab and G#. |


## Methods

>**getFlat(  )** &rarr; {string}

Returns the flat representation of the note.

**Returns** {string}



**getSharp(  )** &rarr; {string}

Returns the sharp representation of the note.

**Returns** {string}



**getTransposition( halfSteps )** &rarr; {Note}

Gets a new Note transposed to the specificed half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

**Returns** {Note}



**Params:**

| name | type | description |
| --- | --- | --- |
| halfSteps | int | The amount of half steps. Negative numbers transpose down, positives transpose up. |
**isFlat(  )** &rarr; {Boolean}

Returns true if note is flat.

**Returns** {Boolean}



**isNatural(  )** &rarr; {boolean}

Returns true if the note is natural, ie it has no sharps or flats.

**Returns** {boolean}



**isSharp(  )** &rarr; {Boolean}

Returns true if the note is sharp.

**Returns** {Boolean}



**isValid( note )** &rarr; {boolean}

Checks if a note is valid. Case sensitive.

**Returns** {boolean}



**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | String representation of a note, such as C, Ab and G#. |
**setNote( note )**

Sets the note from a string. Case insensitive.



**Params:**

| name | type | description |
| --- | --- | --- |
| note | string | Case insensitive note string such as C, Ab and G#. |
**toString(  )** &rarr; {String}

Converst the Note to its string.

**Returns** {String}



**transpose( halfSteps )** &rarr; {Note}

Transposes the current note to the specified half steps. If the current
note is flat, it returns flat, otherwise sharp is returned.

**Returns** {Note}



**Params:**

| name | type | description |
| --- | --- | --- |
| halfSteps | integer | The amount of half steps. Negative numbers transpose down, positives transpose up. |
