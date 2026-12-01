To play on an existing server, get its address and a player account from the operator, then follow [[Playing and clients|Playing-and-Clients]]. To run a local development server, use the steps below.

## Build from source

Install Git, Node.js 24 and pnpm 10. Open a terminal in the directory where you keep your projects and run these commands.

```sh
git clone https://github.com/Dancerainer/elsword-web-pvp.git
cd elsword-web-pvp
pnpm install --frozen-lockfile
pnpm build
```

The build produces the browser bundle. You can run `pnpm run test:source` and `pnpm run test:network` at this point to check the public checkout and the source-only network cases.

## Prepare a playable resource set

Supply a compatible resource tree prepared from inputs you are authorized to use. A playable installation needs character and stage manifests, UI, audio and the WebAssembly modules named in the native manifest. Put the prepared tree in `artifacts/` at the repository root, or set `RF_ASSET_ROOT` to its location before starting the server.

If another project directory already contains a prepared `artifacts/` tree, run `node tools/prepare-online.mjs <project-directory>` from your new checkout. Pass the **parent** of the prepared `artifacts/` directory. The [project README](https://github.com/Dancerainer/elsword-web-pvp/blob/main/README.md) lists the required inputs and the server startup commands.

## Start the local server and sign in

For a first-time browser setup, enable authenticated resource downloads. From the repository root in PowerShell, run the following.

```powershell
$env:RF_RESOURCE_DELIVERY = '1'
pnpm start
```

On a POSIX shell, use `RF_RESOURCE_DELIVERY=1 pnpm start`. Keep the server running and open `http://127.0.0.1:4196/` in a WebGL-capable browser. The terminal prints the generated local account names. With the default settings, the ordinary player credentials are in `runtime/dev-player-account.json`. Use that account to sign in and select **Free practice** in the lobby.

On an existing installation, a saved resource-delivery preference takes precedence over the environment default. If the browser reports that remote asset downloads are disabled, a GM can enable them under **Assets and accounts**. A matching packaged client can also load its assets locally. See the [server setup guide](https://github.com/Dancerainer/elsword-web-pvp/blob/main/docs/PUBLIC_ONLINE.md).
