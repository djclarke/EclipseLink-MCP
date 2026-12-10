# Third-party notices: AdventureWorks sample database

This folder contains no third-party files. `install.sh` downloads them when the database is built, and the
image built from `Dockerfile` contains the data they produce. Both are under the MIT License. The image carries
this file at `/usr/share/doc/adventureworks/NOTICE.md`, and its base image, the official `postgres:17`, carries the
notices for PostgreSQL (PostgreSQL License) and its Debian packages under `/usr/share/doc`.

- **AdventureWorks OLTP data** (CSV files), from Microsoft's
  [sql-server-samples](https://github.com/microsoft/sql-server-samples) repository,
  release `adventureworks`, file `AdventureWorks-oltp-install-script.zip`.
- **AdventureWorks for Postgres** (`install.sql`, `update_csvs.rb`), by Lorin Thwaits,
  [lorint/AdventureWorks-for-Postgres](https://github.com/lorint/AdventureWorks-for-Postgres),
  commit `b474991f0df1c4bf55ca4735eb0254ca0709eed2`.

AdventureWorks is a fictitious company; names, addresses and other details in the data are invented.

## Microsoft SQL Server Sample Code

```
Microsoft SQL Server Sample Code

Copyright (c) Microsoft Corporation

All rights reserved.

MIT License.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```

## AdventureWorks for Postgres

```
Copyright (c) 2020 Polangeles LTD.

All rights reserved.

MIT License.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in
all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
```
