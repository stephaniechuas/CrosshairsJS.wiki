# Register MFE manifests automatically

Today each MFE calls registerManifest itself, through crosshairsCall, in its own code. The idea is to keep that method but stop making developers call it.

• **Build plugin:** the Rsbuild, Rspack and webpack plugins, which teams already add to tag functions and styles, could inject the registerManifest call into each MFE’s bundle. It would run in the browser when the bundle loads.

• **Federation runtime plugin: ** it already sees each remote load in the browser. It could fetch crosshairs.manifest.json from next to remoteEntry.js and register it, which would cover MFEs built without the plugin.

• ** Manual call:** stays as a fallback for unusual setups.
Registering twice is harmless, so all three can run together and whichever fires first wins.

• **Fill the repository from package.json:** when the build plugin writes the manifest, it reads the MFE’s package.json and adds the repository URL if the manifest doesn’t declare one. Doctor should then pass when that worked. Until this ships, doctor fails when the manifest has no repository.