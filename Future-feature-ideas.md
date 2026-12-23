### Register MFE manifests automatically

Today each MFE calls registerManifest itself, in its own code. The idea is to stop making developers call it.

• **Build plugin:** the Rsbuild, Rspack and webpack plugins, which teams already add to tag functions and styles, could inject the registerManifest call into each MFE’s bundle. It would run in the browser when the bundle loads.

• **Federation runtime plugin:** it already sees each remote load in the browser. It could fetch crosshairs.manifest.json from next to remoteEntry.js and register it, which would cover MFEs built without the plugin.

• **Manual call:** stays as a fallback for unusual setups.
Registering twice is harmless, so all three can run together and whichever fires first wins.

• **Fill the repository from package.json:** when the build plugin writes the manifest, it reads the MFE’s package.json and adds the repository URL if the manifest doesn’t declare one. Doctor should then pass when that worked. Until this ships, doctor fails when the manifest has no repository.

### Other auto set up:

What developers do by hand in 0.5.0, going by each package’s README, and what the build plugin could take over:

1.  Plugin options: they type mfe, ownerTeam and buildId. If it is not available, plugin could read the MFE name from the Module Federation config and the build ID from the git commit or CI, so only the team is left.

2.  Shipping the manifest: they copy crosshairs.manifest.json next to remoteEntry.js. The plugin could write it into the build output.

3.  Host boot list: the host fetches each remote’s manifest and passes them to boot(). Auto-registering (idea 1) removes this.

4.  Federation runtime plugin: they add crosshairsFederationPlugin() and map remote names to MFE names. The plugin could add it to the federation config, since it already knows the remotes.

5.  Dev sink: they add crosshairsDevMiddleware to their dev server. The Rsbuild plugin could mount it on npm start.

```
// rsbuild.config.ts (proposed)
import { pluginCrosshairs } from '@crosshairsjs/build-plugin/rsbuild';

export default defineConfig({
  plugins: [
    pluginModuleFederation({ name: 'remote_search', exposes: { './App': './src/mount.tsx' } }),
    pluginCrosshairs({ ownerTeam: 'team-search' }),
    // mfe: from the federation name, unless set
    // buildId: from the git commit or CI, unless set
    // manifest: stub written to src on npm start if missing, repository from package.json,
    //   then emitted next to remoteEntry.js and registered when the remote loads
    // federation runtime plugin and dev sink: added automatically
  ],
});
```