This library can compress SQL, in addition to minifying it, by removing all unnecessary white spaces.

However, while the default minification is always a safe operation, compression may be not when applied to pseudo-SQL.

Pseudo SQL is what contains dynamic variables inside, which depending on the syntax may result in compression
removing spaces around variables, which in turn may change the SQL after the variable values are injected.

**Example:**

```sql
SELECT * FROM table WHERE col = $(prop) ORDER BY
```

After compression it will be:

```sql
SELECT*FROM table WHERE col=$(prop)ORDER BY
```

And if variable `$(prop)` represents a number, it will fused with the `ORDER` clause, producing an invalid SQL.

This happens because in regular SQL symbol `)` never needs a space after it.

## SQL Variables compatible with SQL compression

The following variable syntax inside SQL is safe to be used with SQL compression:

* `$1, $2, ...`
* `${prop1}, ${prop2},...`

## SQL Variables incompatible with SQL compression

The following variable syntax may result in breaking dynamic SQL after compression:

* `$(prop)`
* `$[prop]`
* `$<prop>`
* `$/prop/`
