## Advanced Examples


#### Multi-line text strings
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
