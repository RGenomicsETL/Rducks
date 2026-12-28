## Resubmission

This is a resubmission of Rducks 0.1.2, which was not yet published, with the
version raised to 0.1.3. In reply to the reviewer's comments on 0.1.2:

* 'DuckDB' in the Title is now in single quotes.
* 'UDFs' in the Description is now in single quotes.
* NNG is now written out as 'nanomsg next generation', in single quotes.

There are no code changes since 0.1.2.

## New submission

Rducks registers R functions as 'DuckDB' user-defined functions. It builds a
'DuckDB' extension at installation and loads it into 'DuckDB' connections
opened with the 'duckdb' package.

## R CMD check results

On the CRAN incoming pretest of 0.1.2 (r-devel on Windows and Debian) the only
NOTE was the new-submission note. Besides the three words fixed above, it also
listed 'vendored' as possibly misspelled; that is the usual term for bundled
third-party sources and is spelled as intended.
