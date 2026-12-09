# workspace-meta

## 0.1.7

### Patch Changes

- d4a32e7: Errors thrown when creating the config file, loading the config, or reading a template file now keep the original error as their `cause`.

## 0.1.6

### Patch Changes

- 152fe0a: Use Node.js 22.23.4 for development and update `@types/node` to 22.x.
- b5031ba: Update `@inquirer/prompts` to v8 and refresh dependencies to resolve known vulnerabilities.

## 0.1.5

### Patch Changes

- c15e229: Upgrade dependencies and use trusted publishing

## 0.1.4

### Patch Changes

- d8c6d49: Add includeRootPackage option to configuration. When set to true, the root package will be included in workspace discovery and plugins will run on it alongside workspace packages.

## 0.1.3

### Patch Changes

- 96a9f4a: Add ensureFileFromTemplate helper function that allows copying template files from the config directory to packages. This is useful for maintaining consistent configuration files across packages.
- 9ae0e68: Add configDirectory and workspacePackages fields to PluginContext. Plugins now have access to:
  - configDirectory: The path to the config directory (inferred as `${workspacePath}/.workspace-meta`)
  - workspacePackages: Information about all packages in the workspace, allowing plugins to reference other packages

- 92a3f7a: Remove preinstall script
- 0259ae9: Fix prettier formatter to only format files that Prettier can parse. The formatter now uses Prettier's `getFileInfo` API to check if a file has an inferred parser before attempting to format it, preventing errors on unsupported file types.

## 0.1.2

### Patch Changes

- 65f19e6: Fix tsc build to output to dist

## 0.1.1

### Patch Changes

- d9f795b: Always ask for custom package path
