## Advanced Examples

This library can correctly minify and compress a PostgreSQL script of any size or complexity, including text blocks with line breaks and tabs in them, as shown in the examples below.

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

#### Conclusion

With the help of this library you can focus on implementing and documenting your queries as external files:

```sql
/*
    Test query that inserts a whole text document.
*/

INSERT INTO documents (id, content)
VALUES (${id}, -- inserting a whole text document here:
'
	Text starts with a line break,
	with a tab inside text:	,
	ending with another line break.
');
```

that will be minified into a single-line query:
```sql
INSERT INTO documents (id, content) VALUES (${id}, E'\nText starts with a line break,
\nwith a tab inside text:\t,\nending with another line break.\n');
```

or even shorter, with option [compress] set:

```sql
INSERT INTO documents(id,content)VALUES(${id},E'\nText starts with a line break,
\nwith a tab inside text:\t,\nending with another line break.\n');
```

[compress]:https://github.com/vitaly-t/pg-minify#optionscompress--boolean
