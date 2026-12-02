# Viaalink `ttyd` Builds

Verified, statically linked [`ttyd`](https://github.com/tsl0922/ttyd) binaries for Linux
x86_64, Linux aarch64 and Windows, with a `SHA256SUMS.txt` for every release. They include the
upstream security and stability fixes listed in each release's notes, and they are the binaries
the [Viaalink CLI](https://github.com/viaalink/cli) installs.

## Download

```bash
TAG=v1.7.7-viaalink.2
curl -fsSLO https://github.com/viaalink/ttyd-builds/releases/download/$TAG/ttyd.x86_64
curl -fsSLO https://github.com/viaalink/ttyd-builds/releases/download/$TAG/SHA256SUMS.txt
sha256sum -c --ignore-missing SHA256SUMS.txt
chmod +x ttyd.x86_64 && ./ttyd.x86_64 --version
```

Swap `ttyd.x86_64` for `ttyd.aarch64` or `ttyd.win32.exe` as needed. All releases:
[Releases](https://github.com/viaalink/ttyd-builds/releases).

## Test and automate terminals with ttyd

Two open-source packages from Viaalink build on ttyd:

### [`@viaalink/ttyd-client`](https://www.npmjs.com/package/@viaalink/ttyd-client)

Run commands in a ttyd terminal from Node.js, without a browser. Open a session, type into it,
resize it, wait for text and collect the output: for tests, CI scripts and automation.

```bash
npm install @viaalink/ttyd-client
```

```ts
import { TtydSession } from '@viaalink/ttyd-client';

const session = new TtydSession({ url: 'http://127.0.0.1:7681' });
await session.connect();
console.log(await session.execute('uname -a'));
await session.close();
```

### [`@viaalink/playwright-terminal-kit`](https://www.npmjs.com/package/@viaalink/playwright-terminal-kit)

Test CLI and TUI applications in a real browser terminal with Playwright: start ttyd, type,
press keys, wait for text, and compare text or pixel snapshots of the screen.

```bash
npm install -D @viaalink/playwright-terminal-kit @playwright/test
```

```ts
import { test } from '@viaalink/playwright-terminal-kit';

test('CLI shows help', async ({ terminal }) => {
  await terminal.runCommand('my-cli --help');
  await terminal.waitForText('Usage:');
});
```

The Playwright kit starts ttyd for you: set `TTYD_BIN` to the binary you downloaded above.

## Upstream attribution & license

`ttyd` is created by Shuanglei Tao ([`tsl0922/ttyd`](https://github.com/tsl0922/ttyd)) and
distributed under the **MIT License** (see [`LICENSE`](./LICENSE)).

Each release records the upstream `tsl0922/ttyd` base commit and every upstream pull request
included, with credit to its author and a link to the original.

Maintained by [Viaalink](https://viaalink.com).
