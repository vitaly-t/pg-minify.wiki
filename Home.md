## Advanced Examples

This library can correctly minify SQL of any complexity, including text blocks with line breaks and tabs in them, as shown in the examples below.

#### Multi-line text blocks
```sql
UPDATE test
SET values = 'one
              two
              three';
```
are concatenated with `\n`, injecting `E` in front, if it is not there:
```sql
UPDATE test SET values = E'one\ntwo\nthree';
```
Also, the first string is trimmed on the right (removing tabs and spaces), the last one is trimmed on the left, and all strings in between are trimmed on both sides.

#### Tabs in text blocks
```sql
SELECT '   first   second   third   '
```
are replaced with `\t`, injecting `E` in front, if it is not there:
```sql
SELECT E'\tfirst\tsecond\tthird\t'
```