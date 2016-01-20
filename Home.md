## Advanced minification examples

#### Multi-line text strings
```sql
UPDATE test SET values = 'one
two
three';
```
are concatenated with `\n`, injecting `E` in front, if it is not there:
```sql
UPDATE test SET values = E'one\ntwo\nthree';
```
