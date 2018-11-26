Current command line help output:

`--===[ Noriben v1.8.3`
`--===[ Brian Baskin [brian@thebaskins.com / @bbaskin]`
`usage: Noriben.py [-h] [-c CSV] [-p PML] [-f FILTER] [--config CONFIG]`
                  `[--hash HASH] [--hashtype {MD5,SHA1,SHA256}] [--headless]`
                  `[-t TIMEOUT] [--output OUTPUT] [--yara YARA] [--generalize]`
                  `[--cmd CMD] [-d] [--troubleshoot] [--append APPEND]`

`optional arguments:`
  `-h, --help            show this help message and exit`
  `-c CSV, --csv CSV     Re-analyze an existing Noriben CSV file`
  `-p PML, --pml PML     Re-analyze an existing Noriben PML file`
  `-f FILTER, --filter FILTER`
                        `Specify alternate Procmon Filter PMC`
  `--config CONFIG       Specify configuration file`
  `--hash HASH           Specify hash whitelist file`
  `--hashtype {MD5,SHA1,SHA256}`
                        `Specify hash type`
  `--headless            Do not open results on VM after processing`
  `-t TIMEOUT, --timeout TIMEOUT`
                        `Number of seconds to collect activity`
  `--output OUTPUT       Folder to store output files`
  `--yara YARA           Folder containing YARA rules`
  `--generalize          Generalize file paths to environment variables.`
                        `Default: True`
  `--cmd CMD             Command line to execute (in quotes)`
  `-d, --debug           Enable debugging`
  `--troubleshoot        Pause before exiting for troubleshooting`
  `--append APPEND       Specify external filter files (Wildcard supported)`