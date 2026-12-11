# Third-party notices: Chinook sample database

The Chinook database itself is not committed to this repository. `setup-postgresql.sh` (and, for the tests,
`ChinookDatabase`) downloads it when the database is built, into `target/chinook/`, which is never committed:

- **Chinook database 1.4.5** (`Chinook_PostgreSql.sql`), by Luis Rocha,
  [lerocha/chinook-database](https://github.com/lerocha/chinook-database), tag `v1.4.5`, checked by SHA-256.
  MIT License.

The sample does commit material derived from Chinook, and that material is covered by the notice below:

- table and column names, in the generated definition (`chinook-generated`), the music-store model, and the SQL
  scripts in `db/` and `h2/` that add lock versions, keys, accounts and history tables to them;
- artist, album, track, customer and employee names and other values quoted from the data in the README,
  `SCENARIOS.md`, the named reports and queries, and the tests.

Per the upstream README, the artists, albums and tracks come from a real iTunes library, and the customers and
employees are fictitious.

## Chinook Database

```
Chinook Database
--------------------------------------
Copyright (c) 2008-2024 Luis Rocha

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated
documentation files (the "Software"), to deal in the Software without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and
to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
```
