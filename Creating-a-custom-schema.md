# Overview

A custom `.buildschema.json` schema allows you to provide documentation and type annotations for your MSBuild project, `targets` and/or `props` files, allowing the MSBuild Editor to provide a much better experience for their properties, items, targets, and metadata.

# Location

The MSBuild Editor will attempt to locate a sidecar schema for the project file and every `targets` and `props` file that it reads via direct and transitive import.

The sidecar schema must have the same name as the MSBuild file with the additional extension `.buildschema.json`. For example, the sidecar schema
 for `Hello.csproj` would be `Hello.csproj.buildschema.json`, and the sidecar schema for `MyBuildLogic.targets` would be `MyBuildLogic.targets.buildschema.json`.

# Editing

A JSON schema is available to provide IntelliSense and validation when editing `.buildschema.json` files. It is located at https://github.com/mhutch/MonoDevelop.MSBuildEditor/blob/main/MonoDevelop.MSBuild/Schemas/buildschema.json.

To use this schema in Visual Studio, paste the above URL into the *Schema* field at the top of the JSON source editor. You will need to do this separately for every `.buildschema.json` file. This association will be persisted in the `.sln` file.

For Visual Studio Code, an association can be set up in `.vscode/settings.json` that affects all `.buildschema.json` files on your machine or in a particular repository:

```json
{
  "files.associations": {
    "*.buildschema.json": "jsonc"
  },
  "json.schemas": [
    {
      "fileMatch": [
        "/*.buildschema.json"
      ],
      "url": "https://github.com/mhutch/MonoDevelop.MSBuildEditor/blob/main/MonoDevelop.MSBuild/Schemas/buildschema.json"
    }
  ],
}
```

# Structure

Examples of build schemas can be found in [main/MonoDevelop.MSBuild/Schemas](https://github.com/mhutch/MonoDevelop.MSBuildEditor/tree/main/MonoDevelop.MSBuild/Schemas).

## Toplevel

A `.buildschema.json` file contains a JSON object with the following toplevel keys. All of them are optional:

```jsonc
{
  "license": "Copyright information",
  "intellisenseImports": [
    // additional schemas to be imported only when directly editing the file for which this is a sidecar
  ],
  "properties": {
    // definitions of properties
  },
  "items": {
    // definitions of items and their metadata
  },
  "targets": {
    // definitions of properties
  },
  "metadata": {
    // definitions of metadata that applies to multiple items
  }
  "types": {
    // definitions of custom types
  },
}
```