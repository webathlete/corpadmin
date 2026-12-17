# Angular 17 to 22.3.0 upgrade (Windows, no PowerShell, Artifactory with quarantine)

All commands are for **Command Prompt (cmd.exe)**. PowerShell is not needed.

## How this works

Two things run in parallel:

1. **Scan request (slow, depends on other teams).** A script builds one consolidated list of every unavailable library version needed for Angular 18, 19, 20, 21 and 22. You submit it for scanning.
2. **Migration (start now).** npm's `before` setting makes npm ignore versions published after a given date, so it picks the lower compatible versions that are already available. For example, with `before=2026-11-20` npm uses `ip-address@10.7.6` instead of the quarantined `10.7.7`.

`2026-11-20` is used throughout, since Angular 22.3.0 was released on Nov 18, 2026. If your Artifactory was last up to date on a different day, use that date.

## 1. Setup (once)

1. Install **Node 22.22.3 or later in the 22.x line**.
2. Create this structure, and save the two scripts from [section 6](#6-scripts):

   ```
   workspace\
   ├── your-app\
   └── ng-tools\
       ├── bump.mjs
       └── upgrade-report.mjs
   ```
3. Install the one package the script needs:

   ```bat
   cd ng-tools
   npm i semver --before=2026-11-20
   ```

## 2. Generate the consolidated list and submit it

Run this **first, while your app is still on Angular 17**:

```bat
cd ..\your-app
node ..\ng-tools\upgrade-report.mjs 2026-11-20
```

It takes around 10 minutes. It works in a temp folder, so it does not change your `package.json` or lockfile. It only resolves versions and checks whether they can be downloaded; it installs nothing.

If your registry needs a bearer token for direct requests, run `set "TOKEN=your-token"` first.

It creates:

- `scan-request.csv`: the consolidated list, opens in Excel
- `scan-request.txt`: the same list as plain `package@version` lines

Columns in the CSV:

| Column | Meaning |
|---|---|
| `priority` | `1 - BLOCKING`: unavailable even with the date applied, so it can stop the migration. `2 - Can wait`: only needed for the latest versions; the migration can go ahead without it. |
| `package`, `required_version` | What to request |
| `angular_versions` | Which upgrade steps need it (18 to 22) |
| `registry_response` | `403` usually means blocked or quarantined, `404` means not found |
| `highest_lower_available` | Newest older version you can download today |
| `lower_is_compatible` | `yes` if that older version satisfies every package that depends on it |
| `required_by` | Who needs it and with what version range, for justification |

The list reflects the day you run it. Re-run it if your dependencies change.

### Request template

> Hi team, we are upgrading [app name] from Angular 17 to 22.3.0. Attached is the consolidated list of npm package versions required for the upgrade that are currently unavailable or quarantined in Artifactory. Could you please scan them and make the approved versions available?
>
> Items marked "1 - BLOCKING" are needed to continue the migration, so please prioritize those. Items marked "2 - Can wait" are newer versions we would move to after approval. If any version fails the scan, please let us know so we can pick an alternative.

## 3. Migrate in the meantime

### Step 1. Create a branch and set the date

```bat
git checkout -b upgrade/angular-22
(echo.& echo before=2026-11-20)>> .npmrc
set "NG_DISABLE_VERSION_CHECK=1"
```

Run the `set` line again if you open a new Command Prompt window.

### Step 2. Bump to 18

```bat
node ..\ng-tools\bump.mjs 18
```

This updates Angular, CLI, Material/CDK, TypeScript and zone.js in `package.json`. Update your other Angular-dependent libraries by hand now (NgRx, angular-eslint, ag-grid etc).

### Step 3. Clean install

```bat
if exist node_modules rmdir /s /q node_modules
if exist .angular rmdir /s /q .angular
if exist package-lock.json del package-lock.json
npm install
```

Once the install succeeds:

```bat
git add -A
git commit -m "Bump to Angular 18"
```

### Step 4. Run the migrations

Run these one line at a time:

```bat
npx ng update @angular/core --migrate-only --from 17 --to 18 --allow-dirty
npx ng update @angular/cli --migrate-only --from 17 --to 18 --allow-dirty
npx ng update @angular/material --migrate-only --from 17 --to 18 --allow-dirty
npm install
```

Skip the Material line if you don't use it.

### Step 5. Verify and commit

```bat
npx ng build
npx ng test
git add -A
git commit -m "Upgrade to Angular 18"
```

### Step 6. Repeat Steps 2-5 for each version

| Done | Bump command | `--from` | `--to` |
|---|---|---|---|
| [ ] | `node ..\ng-tools\bump.mjs 18` | 17 | 18 |
| [ ] | `node ..\ng-tools\bump.mjs 19` | 18 | 19 |
| [ ] | `node ..\ng-tools\bump.mjs 20` | 19 | 20 |
| [ ] | `node ..\ng-tools\bump.mjs 21` | 20 | 21 |
| [ ] | `node ..\ng-tools\bump.mjs 22` (pins 22.3.0) | 21 | 22 |

### Creating a new blank Angular 22 app (optional)

```bat
set "npm_config_before=2026-11-20"
npx -p @angular/cli@22.3.0 ng new new-app
```

## 4. If an install is still blocked

| Problem | What to do |
|---|---|
| `E403` or `E404`, and the CSV shows `lower_is_compatible = yes` | Pin the lower version with an override in `package.json` (example below), delete `package-lock.json`, run `npm install` again. |
| `E403` or `E404`, and the CSV shows `no` or `none` | Try an earlier `before` date. If that doesn't help, this one has to wait for the scan. |
| `ETARGET` | Something needs a version newer than your date. Move the date later. |
| `ERESOLVE` | Often a third-party library that doesn't support that Angular version yet. Upgrade that library. Avoid `--force`. |

Override example, using values from the `package`, `required_version` and `highest_lower_available` columns:

```json
"overrides": {
  "ip-address@10.7.7": "10.7.6"
}
```

If the package is listed directly in your `dependencies` or `devDependencies`, change its version there instead. npm does not allow an override that conflicts with a direct dependency.

## 5. After the scan is approved

1. Remove the `before=` line from `.npmrc`, and close any Command Prompt where you set `npm_config_before`.
2. Remove any overrides you added.
3. Delete `node_modules` and `package-lock.json`, then run `npm install`.
4. Run `npx ng build` and `npx ng test`, then commit the new lockfile.

If only part of the list was approved, keep the `before` line until the rest is.

## What was tested

- The full 17→18→19→20→21→22 sequence, on a fresh app with Material, against a simulated registry with everything after Nov 20, 2026 unavailable. It installed, migrated and built at every step.
- `upgrade-report.mjs` against a simulated registry returning 403 for quarantined versions and 404 for missing ones.
- Testing was on Linux. The Command Prompt commands have not been run on Windows, and nothing has been run against your actual Artifactory or your app's code.

## 6. Scripts

### bump.mjs

```javascript
// Run from the app folder:  node ../ng-tools/bump.mjs 18   (then 19, 20, 21, 22)
import fs from 'node:fs';
const V = {
  18: { ng: '~18.2.0', typescript: '~5.5.4', zone: '~0.14.10' },
  19: { ng: '~19.2.0', typescript: '~5.8.3', zone: '~0.15.0' },
  20: { ng: '~20.3.0', material: '~20.2.0', typescript: '~5.9.3', zone: '~0.15.0' },
  21: { ng: '~21.2.0', typescript: '~5.9.3', zone: '~0.15.0' },
  22: { ng: '22.3.0',  typescript: '~6.0.2', zone: '~0.15.0' },
};
const t = V[process.argv[2]];
if (!t) { console.error('Usage: node bump.mjs 18|19|20|21|22'); process.exit(1); }
const official = /^(@angular\/(animations|build|cdk|cli|common|compiler|compiler-cli|core|elements|forms|language-service|localize|material|material-moment-adapter|material-date-fns-adapter|material-luxon-adapter|platform-browser|platform-browser-dynamic|platform-server|router|service-worker|ssr)|@angular-devkit\/build-angular)$/;
const pkg = JSON.parse(fs.readFileSync('package.json'));
for (const s of ['dependencies', 'devDependencies']) for (const k in pkg[s] ?? {}) {
  const v = official.test(k) ? (/^@angular\/(cdk$|material)/.test(k) && t.material || t.ng) : k === 'typescript' ? t.typescript : k === 'zone.js' ? t.zone : null;
  if (v) { console.log(`${k}: ${pkg[s][k]}  ->  ${v}`); pkg[s][k] = v; }
}
fs.writeFileSync('package.json', JSON.stringify(pkg, null, 2) + '\n');
```

### upgrade-report.mjs

```javascript
// Run from the app folder, while it is still on Angular 17:
//   node ../ng-tools/upgrade-report.mjs 2026-11-20
// Resolves the dependencies for Angular 18-22 in a temp folder (your app is not modified),
// checks every version against your registry, and writes ONE consolidated list.
import fs from 'node:fs';
import os from 'node:os';
import path from 'node:path';
import { execSync, execFileSync } from 'node:child_process';
import { fileURLToPath } from 'node:url';
import semver from 'semver';

const date = process.argv[2];
if (!/^\d{4}-\d{2}-\d{2}$/.test(date ?? '')) { console.error('Usage: node upgrade-report.mjs YYYY-MM-DD'); process.exit(1); }
const here = path.dirname(fileURLToPath(import.meta.url));
const reg = execSync('npm config get registry').toString().trim().replace(/\/$/, '');
const headers = process.env.TOKEN ? { Authorization: `Bearer ${process.env.TOKEN}` } : {};
const env = Object.fromEntries(Object.entries(process.env).filter(([k]) => k.toLowerCase() !== 'npm_config_before'));
const npmrc = fs.existsSync('.npmrc') ? fs.readFileSync('.npmrc', 'utf8').replace(/^\s*before\s*=.*$/gm, '') : null;
const original = fs.readFileSync('package.json');

const found = new Map(), failures = [], warnings = [];
function collect(lock, major, capped) {
  const { packages } = lock;
  const nameOf = (p) => packages[p].name ?? p.split('node_modules/').pop();
  const locate = (from, dep) => {
    for (let base = from; ; ) {
      const c = (base ? base + '/' : '') + 'node_modules/' + dep;
      if (packages[c]) return c;
      if (!base) return null;
      const i = base.lastIndexOf('/node_modules/');
      base = i < 0 ? '' : base.slice(0, i);
    }
  };
  const get = (p) => {
    const k = `${nameOf(p)}@${packages[p].version}`;
    if (!found.has(k)) found.set(k, { name: nameOf(p), version: packages[p].version, now: new Set(), later: new Set(), by: new Map() });
    return found.get(k);
  };
  for (const [p, info] of Object.entries(packages)) {
    if (p.includes('node_modules/') && !info.link && info.version) get(p)[capped ? 'now' : 'later'].add(major);
  }
  for (const [p, info] of Object.entries(packages)) {
    const deps = { ...info.dependencies, ...info.optionalDependencies, ...(p ? {} : info.devDependencies) };
    for (const [dep, range] of Object.entries(deps)) {
      const t = locate(p, dep);
      if (t && !packages[t].link && packages[t].version) get(t).by.set(p ? `${nameOf(p)}@${info.version}` : 'package.json', range);
    }
  }
}

for (const major of [18, 19, 20, 21, 22]) for (const capped of [true, false]) {
  const label = `Angular ${major}, ${capped ? `versions before ${date}` : 'latest versions'}`;
  process.stdout.write(`Resolving ${label} ... `);
  const dir = fs.mkdtempSync(path.join(os.tmpdir(), 'ng-report-'));
  try {
    fs.writeFileSync(path.join(dir, 'package.json'), original);
    if (npmrc !== null) fs.writeFileSync(path.join(dir, '.npmrc'), npmrc);
    execFileSync(process.execPath, [path.join(here, 'bump.mjs'), String(major)], { cwd: dir, stdio: 'ignore' });
    const cmd = 'npm install --package-lock-only --ignore-scripts --no-audit --no-fund' + (capped ? ` --before=${date}` : '');
    const run = (extra) => execSync(cmd + extra, { cwd: dir, env, stdio: 'pipe', timeout: 600000 });
    try { run(''); } catch (e) {
      if (!String(e.stderr).includes('ERESOLVE')) throw e;
      run(' --legacy-peer-deps');
      warnings.push(`${label}: peer dependency conflict (probably a third-party library to upgrade). Resolved with --legacy-peer-deps for this report only.`);
    }
    collect(JSON.parse(fs.readFileSync(path.join(dir, 'package-lock.json'))), major, capped);
    console.log('ok');
  } catch (e) {
    console.log('FAILED');
    failures.push(`${label}\n${String(e.stderr || e.message).split('\n').filter(l => /error/i.test(l)).slice(0, 12).join('\n')}`);
  } finally { fs.rmSync(dir, { recursive: true, force: true }); }
}

const cache = new Map();
const status = (n, v) => {
  const k = `${n}@${v}`;
  if (!cache.has(k)) cache.set(k, fetch(`${reg}/${n}/-/${n.split('/').pop()}-${v}.tgz`, { method: 'HEAD', headers }).then(r => r.status, () => 0));
  return cache.get(k);
};
const ok = (s) => s >= 200 && s < 300;
const queue = [...found.values()], rows = [];
console.log(`Checking ${queue.length} package versions against ${reg}`);
await Promise.all(Array.from({ length: 8 }, async () => {
  for (let e; (e = queue.pop());) {
    const code = await status(e.name, e.version);
    if (code === 401) { console.error('401 from registry. Set the TOKEN environment variable and run again.'); process.exit(1); }
    if (ok(code)) continue;
    let all = [];
    try { const r = await fetch(`${reg}/${e.name}`, { headers }); if (r.ok) all = Object.keys((await r.json()).versions ?? {}); } catch {}
    let best = '';
    for (const c of semver.rsort(all.filter(c => !semver.prerelease(c) && semver.lt(c, e.version))).slice(0, 40)) {
      if (ok(await status(e.name, c))) { best = c; break; }
    }
    const ranges = [...e.by.values()].filter(x => semver.validRange(x));
    const fits = best && ranges.every(x => semver.satisfies(best, x));
    rows.push({
      priority: e.now.size ? '1 - BLOCKING' : '2 - Can wait',
      package: e.name, required_version: e.version,
      angular_versions: [...new Set([...e.now, ...e.later])].sort().join(' '),
      registry_response: code === 403 ? '403 blocked or quarantined' : code === 404 ? '404 not found' : code === 0 ? 'no response' : String(code),
      highest_lower_available: best || 'none',
      lower_is_compatible: !best ? 'n/a' : fits ? 'yes' : 'no',
      required_by: [...e.by].map(([w, x]) => `${w} (${x})`).join(' | '),
    });
  }
}));

rows.sort((a, b) => a.priority.localeCompare(b.priority) || a.package.localeCompare(b.package) || semver.compare(a.required_version, b.required_version));
const cols = ['priority', 'package', 'required_version', 'angular_versions', 'registry_response', 'highest_lower_available', 'lower_is_compatible', 'required_by'];
const q = s => `"${String(s).replace(/"/g, '""')}"`;
fs.writeFileSync('scan-request.csv', [cols.join(','), ...rows.map(r => cols.map(c => q(r[c])).join(','))].join('\r\n') + '\r\n');
fs.writeFileSync('scan-request.txt', rows.map(r => `${r.package}@${r.required_version}`).join('\r\n') + (rows.length ? '\r\n' : ''));
const blocking = rows.filter(r => r.priority.startsWith('1')).length;
console.log(`\nUnavailable versions: ${rows.length}`);
console.log(`  1 - BLOCKING (needed even with before=${date}): ${blocking}`);
console.log(`  2 - Can wait (only needed for the latest versions): ${rows.length - blocking}`);
console.log('Written: scan-request.csv, scan-request.txt');
for (const w of warnings) console.log(`\nWARNING: ${w}`);
if (failures.length) console.log(`\nINCOMPLETE - these could not be resolved, so their packages are not fully listed:\n\n${failures.join('\n\n')}`);
```
