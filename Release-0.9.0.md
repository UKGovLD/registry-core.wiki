This is a testing release prior to moving to 1.0.0. It is a breaking change from earlier 0.x releases.

## Changes

   * Support for CSV format for both read and update, uses a custom [CSV format](https://github.com/UKGovLD/registry-core/wiki/Api#csv-format). 
   * Allows registration of multiple entities in a single payload, no longer necessary to have explicit RegisterItems in the case where there is more than one entity.
   * Edit operation that supports both registration of new entries and patching of existing entries in a single payload. In combination with CSV supports allow convenient round-trip editing of a register using spreadsheet tools (may need to use Libre/Open office rather than Excel, some Excel versions are fragile handling CSVs).
   * Real delete operation which removes a register tree from the registry completely.
   * [Import/export](https://github.com/UKGovLD/registry-core/wiki/Api#advanced-import-export) of a register tree (as a n-quad dump). Allows selective backup/restore of register tree and brute force replication.
   * Incorporates up to date version of OAuth/OpenID Connect support.
   * Support for partial customization of status [life-cycle](https://github.com/UKGovLD/registry-core/wiki/Life-cycle-customization).
   * Addition of reg:successor (inverse of reg:predecessor) and support and checking that successor is set when setting status to `superseded`.
   * Updated based libraries including Jena (2.13.0). This includes switch to new base library for configuration (appbase) which entails a breaking change to configuration syntax@@