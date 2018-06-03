This library can compress SQL, in addition to minifying it, by removing all unnecessary white spaces.

However, while the default minification is always a safe operation, compression may be not when applied to pseudo-SQL.

Pseudo SQL is what contains dynamic variables inside, which depending on the syntax may result in compression
removing spaces around variables, which in turn may change the SQL after the variable values are injected.

Example:



