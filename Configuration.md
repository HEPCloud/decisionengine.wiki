# Jsonnet language

***

## Migration plan


### 1. Create reference files for current configuration files
- Identify all Python-based configurations that can be internally converted to JSON via the Python `json` module
  - Dump the JSON representation to a file, which will serve as the reference file for that configuration file.
- For any Python-based configuration that cannot be internally converted to JSON:
  - Identify the components of the configuration that cannot be converted to JSON, and make them compliant.
  - Update the affected Python modules to use the JSON-compliant configuration.
  - Dump the JSON-compliant configuration to a file, which will serve as the reference file for that configuration.

### 2. Change all current configuration files to be JSON-compliant
With this step, no internal conversion to JSON is allowed.  The goal here is to actually migrate from the Python-based configuration to the Jsonnet/JSON based one.

- To perform this migration, a script should read the configuration file and try to evaluate it as a JSON document.
- If the evaluation succeeds, then the document should be renamed with a `.jsonnet` extension
- If the evaluation fails, then the document must be adjusted until it is JSON compliant.
  - This might be achieved by creating a migration script that can do simple text replacement (e.g. `True -> true`)
  - Once evaluation as JSON succeeds, the file should be renamed with a `.jsonnet` extension.

### 3. Compare to reference files
- Each `.jsonnet` file should be read in and dumped to a JSON test file.
- The contents of the test file and corresponding reference file must be identical.