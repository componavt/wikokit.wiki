# Introduction #

This guide helps you convert the database of Wiktionary into the machine-readable format. English Wiktionary and Russian Wiktionary are supported now.

# A Step-by-Step Guide #

A step-by-step guide to launching your Wiktionary parser:
  * Download the latest [Wiktionary dump](http://download.wikimedia.org/backup-index.html) (...-pages-articles.xml.bz2, ...-pagelinks.sql.gz and ...-categorylinks.sql.gz)
  * [[Import Wiktionary database into local MySQL database]](MySQL import)
  * [[Load empty Wiktionary parsed database into MySQL]](File wikt_parsed_empty_sql)
  * [[Setup NetBeans environment for parsing]](Setup NetBeans for parsing)

Optional:
  * [[MySQL Workbench]] - how to create the empty SQL-file for the Wiktionary parsed database
  * [[SQLite]] - convert the Wiktionary parsed database (MySQL) into SQLite file
  * [[JNLP and Java WebStart]] - create wiwordik-XX.jar and wiwordik-XX.jnlp files

# See also #
  * [[SQL examples]]
  * [[Index wordlist index_native]](Index wordlist, index_native) - index wordlist for each language  (tables index_native, index_de, index_fr, etc.)