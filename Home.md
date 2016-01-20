### Advanced minification examples

Multi-line text strings
```sql
UPDATE test SET values = 'one
two
three';
```
concatenated with `\n`, and making sure such a string is preceded by `E`
```sql
UPDATE test SET values = E'one\ntwo\nthree';
```
