# Changelog

Written for the developer who pulls this package in: new checks, changed findings,
changed defaults, changed signatures.

## 0.44.2 (2026-12-25)

Upgrading from 0.44.1 changes how `unit-value` converts a temperature counted in a share of a degree. An entry in `%°C`
or `‰°C` that proves a datapoint in `°C` or `°F` is judged as before.

- `values` rule `unit-value`: a recorded number in `%°F`, `‱°F`, `%K` and the like keeps the zero point of its
  temperature — 720000 `‱°F` is 72 °F, no longer 104 °F, and 29515 `%K` is 22 °C. Correct entries of this form were red
  before. In every other product, quotient or power (`W/K`, `°C/h`) a degree stays a step without a zero point.
- `computed`: such a temperature averages or gives its least or greatest value, as `°C` alone does; its sum, difference,
  product and quotient are refused. A temperature step worked out of other kinds (watts by watts per kelvin) converts
  without a zero point, and `mean`, `min` and `max` refuse it beside a temperature.
- A temperature with the power 1 (`K^1`, `°F¹`) is the temperature itself and has its zero point.

## 0.44.1 (2026-12-25)

Upgrading from 0.44.0 adds one encoding; no adapter gets a finding it did not get before.

- `values` rule `unit-value`: `encoding` of an `encoded` place also takes `base64url`, the spelling with `-` and `_` in
  place of `+` and `/`. `base64` stays as strict as before and refuses such a text.

## 0.44.0 (2026-12-21)

Upgrading from 0.43.x changes what `unit-value` takes as a recording: an entry of `test/unit-values.json` whose `file`
is code of the test suite gets a finding it did not get before.

- `values` rule `unit-value`: a `.js`, `.ts`, `.mjs` or `.cjs` file (and their variants) under `test/` is no recording —
  its numbers are the test's own. Name the recorded file the suite plays instead.
- `values` rule `unit-value`: a number that stands only encoded in its recording can prove its datapoint. The new field
  `encoded` names the place — `field`, `encoding` (`base64` or `hex`), `offset`, `bytes` and `order` —, and the rule
  decodes the text and reads exactly these bytes.

## 0.43.0 (2026-11-24)

Upgrading from 0.42.x removes one check; no adapter gets a finding it did not get before.

- Removed check `object-delete-drops-state`: on `delObject` of a `state` object js-controller deletes its value itself
  (`@iobroker/js-controller-adapter` 7.2.5, `adapter.ts`), so a `delState` of the same id beside it is doubled, never
  wrong — the check turned working code red, a form `ioBroker.javascript` carries twice.
- README: the table of checks names `encrypted-native-write` (shipped in 0.19.0 without a row), and a test of the package
  holds the table to `allChecks` — a check without its row, or a row without its check, is red.

## 0.42.0 (2026-11-17)

Upgrading from 0.41.x changes how `unit-value` reads a unit and adds a command; an entry of `test/unit-values.json`
that passed before passes unchanged, and an entry whose unit the old table did not hold, or whose value needs a
product, a least or a greatest value, can now prove its datapoint.

- `values` rule `unit-value`: a unit text is read by the rules of its standards instead of a table of 58 units — the SI
  units with every SI prefix and the units accepted beside them, the usual units of devices, bit and byte with decimal
  and binary prefixes, shares down to `ppt`, temperatures with their zero point, products, quotients and powers, and
  every spelling of the role catalog (`mgdl`, `m` for minutes, `lbs`). Of the 39 units the role catalog names the old
  table held 25. `dB`, `dBm` and each currency convert only to themselves; `rpm` is an angular velocity (no longer
  1/60 Hz), apparent and reactive power stay apart from watts.
- `computed` takes `product`, `min` and `max` beside `sum`, `mean`, `difference` and `quotient` — a size times a share is
  a size. The message for an absolute temperature names the operations that keep it: its mean, its least and its
  greatest value.
- New command `iobroker-adapter-checks units <unit> …`: each unit text with the kinds it measures, as one JSON object,
  for a checker outside the package.
- `admin-i18n`: the languages a settings page is checked in are held by the type check to `ioBroker.Languages` of
  `@iobroker/types` (new dev dependency); the list and its findings are unchanged.

## 0.41.0 (2026-11-16)

Upgrading from 0.40.x changes one check; every adapter whose settings form asks the instance for an own address list gets
a finding it did not get before, and so does an `ip` field without `listenOnAllPorts` or `noInternal`.

- `listen-port-declaration`: the interface of this host is chosen in json-config's own field `type: "ip"` again, with
  `listenOnAllPorts: true` (0.0.0.0, every address) and `noInternal: true` (the host's internal addresses left out) —
  a listener's `bind` field as well as the one interface field of any other adapter. json-config lists the host's
  addresses itself, also while the instance is stopped; the own list of 0.38.0 — a `selectSendTo` field with
  `command: "networkAddresses"` the instance answers — showed a text field whenever the instance did not run, and every
  adapter carried an answer of its own. That form is a finding now; `common.messagebox`, an answer to `networkAddresses`
  and the fleet helper `addressChoices` are no longer asked for. The one-interface rule of 0.37.0 still counts fields of
  both forms.

## 0.40.0 (2026-11-16)

Upgrading from 0.39.x adds a second form to `test/unit-values.json`; every entry that passed before passes unchanged,
and the message for a malformed entry names both forms.

- `values` rule `unit-value`: a value the adapter computes from several recorded numbers (a share, a time left, a sum
  over programs) is proven by the operation over them. `"computed": { "<sum|mean|difference|quotient>": [<terms>] }`
  takes recorded numbers — `{ "recorded", "unit", "file" }`, each standing in its file — or further operations, works the
  result out in the datapoint's unit (a quotient divides the kinds: bytes by bytes per second is a time) and holds the
  inventory value against it within 5 %. Before, such a datapoint stayed red with no form to prove it: its result stands
  in no recording.

## 0.39.0 (2026-11-15)

Upgrading from 0.38.x adds one rule to the `values` command; an inventory judged with `--unit-values` gets a finding
for every number with a unit until `test/unit-values.json` proves its kind.

- `values` rule `unit-value`: the value of a number with a `common.unit` is in that unit.
  `--unit-values test/unit-values.json` names, per kind of datapoint (one device, the same last segment, role and unit; `*` for the
  entries of a list), one datapoint, the number its recording carries, that number's unit and the recorded file under
  `test/` it stands in; converted to `common.unit`, the inventory value lies within 5 % of it. Type, range and unit could
  all be right while the value stood 1024 times too small. Without `--unit-values` the rule is reported as not judged.

## 0.38.0 (2026-11-15)

Upgrading from 0.37.x changes one check; every adapter whose settings form carries a field of type `ip` gets a finding it
did not get before.

- `listen-port-declaration`: the interface of this host is chosen in a `selectSendTo` field with
  `command: "networkAddresses"`, which the running instance answers with the fleet helper `addressChoices`
  (`src/lib/network-address.ts`). json-config's `ip` field lists every address of the host — loopback and link-local
  included — so a user could pick an address the adapter must never use or announce; the instance's own list leaves out
  what an announcement leaves out. A listener's `bind` field of any other form gets a finding (`listenOnAllPorts` is no
  longer asked for: "every address" is the first entry of the list), and so does a field of type `ip` on any other
  adapter. A form with such a choice needs `common.messagebox: true`, a source below `src/` that answers
  `networkAddresses`, and the answer built with `addressChoices` — the helper's own file does not count. The one-interface
  rule of 0.37.0 counts fields of both forms.

## 0.37.0 (2026-11-11)

Upgrading from 0.36.x changes one check; an adapter whose settings form carries a second interface field gets a finding it
did not get before.

- `listen-port-declaration`: an adapter has one own interface. The settings form carries at most one field of type `ip`,
  and a listening adapter (a primary or per-device port in `listenPorts`) chooses it in the field `bind` — listening and
  announcing go over that one interface. A listener that picks an interface in any other field (`networkInterface`, `host`,
  a second field beside `bind`) gets a finding, and so does a client adapter with two `ip` fields. Until now the check held
  only the `bind` field to type `ip`; an interface chosen elsewhere was not the address the admin's port-conflict check
  reads, and a fixed `native.bind` of "0.0.0.0" beside an own interface field passed.

## 0.36.0 (2026-11-07)

Upgrading from 0.35.x changes one check; no adapter gets a finding it did not get before.

- `device-id-scheme`: a third declared form, `"deviceIds": { "assigned": "<where the adapter assigns the id>" }`, for
  device objects that have neither a unit id of their own nor a name the user gives them — the adapter hands the id out
  once (a permanent number, a fixed account name). Like `userNamed`, it is one key with a source of at least eight
  characters. Until now such an adapter could only declare `"unit"` or `userNamed`, and both would have been untrue. The
  check reads the form only; whether an adapter may declare its ids as assigned is decided outside the package.

## 0.35.0 (2026-10-22)

Upgrading from 0.34.x changes one check; no adapter gets a finding it did not get before (measured on the fleet: same
findings before and after).

- `instance-objects-refresh`: a refresh may come from a table — a `for (const … of <table>)` loop (also over
  `Object.entries/keys(<table>)`) whose block writes the loop's id with `extendObject` or with the fleet master
  `KnownObjects.extend`, over a constant whose initializer names the id. `known.extend("<id>", …)` counts like
  `extendObject("<id>", …)`, and the shape it writes is judged the same way. Until now only the literal call counted, so
  an adapter wrote one block per manifest object instead of one loop.

## 0.34.0 (2026-10-21)

Upgrading from 0.33.x adds one check; an adapter whose code reads `process.env` gets a finding it did not get before.

- `process-env` (new): `process.env` in the adapter's code, in exactly the files the repository checker scans for E5049
  (lib/M5000_Code.js: every `.js`/`.mjs`/`.cjs`/`.ts` outside `test/`, `build/`, the admin sources and build scripts,
  no `*.test.*`/`*.config.*`, comments ignored). The checker reports it as an error (a warning with `common.compact: false`)
  and both stop a release — this check says it in every `npm test` instead of at the end of the release run.

## 0.33.0 (2026-10-21)

Upgrading from 0.32.x adds one rule to the `values` command and widens `sentry-disclosure`; an adapter with two datapoints
of one name on a device, or with a `sentry` key whose value is empty or false, gets findings it did not get before.

- `values` → `same-name` (new): no device carries two datapoints with the same name in a language — also across channels,
  both language runs judged, a missing language shows the English name (fleet rule D19). Declarable in
  `test/readable-values.json` like every value rule.
- `sentry-disclosure`: the `sentry` KEY in `common.plugins` decides, as in the repository checker
  (`hasOwnProperty`, lib/M6000_Readme.js) — `"sentry": {}` or `false` asks for the notice too. Until 0.32.0 a falsy value
  passed.

## 0.32.0 (2026-10-15)

Upgrading from 0.31.x adds one rule to the `values` command; an adapter whose two language runs create different ids gets
findings it did not get before.

- `values` → `id-language` (new): every object id of the first system language run must exist in the run in the second
  language and the other way round — channels and devices included, not only states. Object ids are fixed English and never
  depend on the system language (ioBroker review, mcm1957). Declarable in `test/readable-values.json` like every value rule.

## 0.31.0 (2026-10-15)

Upgrading from 0.30.x adds four checks to `allChecks` and makes two existing ones stricter; a repository that breaks one gets
findings it did not get before. Each rule comes from a primary source, and ioBroker.shelly passes all of them.

- `process-handlers` (new): a process-wide `uncaughtException`/`unhandledRejection` handler below `src/`. The adapter class of
  js-controller installs both itself (`packages/adapter/src/lib/adapter/adapter.ts`); a second one runs beside it and, in compact
  mode, sees the errors of every other adapter in the process.
- `no-python` (new): a `.py` file in the repository (outside `node_modules`, `.git`, `build`, `coverage`, `.dev-server`). The build
  and release environment of an adapter is npm only (ioBroker community review, fakeroku#254, yamaha#609).
- `log-language` (new): German in the literal text of a log call (`log.silly|debug|info|warn|error`) or an error construction
  (`new …Error(…)`); an interpolated value in a template does not count. ioBroker review: "use only english wording for all logging
  messages" (ioBroker.repositories #5667).
- `handler-guard` (new): a lifecycle handler registered with `this.on(…)` as a method without `.bind(this)`, or an async handler
  whose body is not one top-level `try` — around it only statements that catch their own rejection (`await x.catch(…)`). An
  arrow-function property is bound by itself. A rejection of an unawaited handler ends the instance.
- `admin-i18n`: the old nested layout `admin/i18n/<lang>/translations.json` is a finding on its own. adapter-core reads
  `<lang>.json` first and warns at every start when it has to fall back ("Looks like you use old structure of i18n").
- `instance-objects-refresh`: every write of a manifest object is judged — a second `extendObject` elsewhere and a
  `setObject`/`setObjectNotExists` that carries the object's shape are the same second source as a full refresh.
- German markers for `english-only` and `log-language`: "Fehler", "beim", "fehlt", "konnte".

## 0.30.0 (2026-10-15)

Upgrading from 0.29.x adds seven rules to `values`; an inventory whose datapoints break one gets findings it did not
get before. Each rule comes from the ioBroker role catalog (`docs/en/dev/stateroles.md`) or the object schema
(`docs/en/dev/objectsschema.md`), and ioBroker.shelly's 3,863 datapoint definitions pass all seven.

- `onoff-as-text`: a text state whose list is exactly one on/off pair (on/off, true/false, yes/no, enabled/disabled,
  active/inactive, open/closed, any case). The catalog gives on/off only as a boolean: `switch`, `sensor`, `indicator`.
- `info-role`: a leaf named firmware, hardware, model, serial(Number), mac(Address), ip(Address) or port whose role is
  not the catalog's info role (`info.firmware`, `info.hardware`, `info.model`, `info.serial`, `info.mac`, `info.ip`,
  `info.port`) or one below it.
- `unit-on-non-number`: a `common.unit` on a boolean or text state.
- `min-above-max`, `step-not-positive`: a range whose minimum lies above its maximum, a step of 0 or below.
- `default-not-allowed`: a `common.def` outside `min`/`max`, or one `common.states` does not name where the list is
  the whole range (a number with a range keeps its special values, as in `state-list`).
- `list-keys-type`: a number state whose list keys are not numbers — the key is the value the state takes.

## 0.29.0 (2026-10-13)

Upgrading from 0.28.x changes no check and no default; `values` gains one option.

- `values --partial-tree`: the dumps are one installation's live tree, not the adapter's full inventory — groups the
  user switched off and devices he does not own are missing there. A declaration in `test/readable-values.json` that
  matches nothing in such a tree, or whose rule nothing there breaks, is not refuted by it: the command reports
  "declaration coverage" as not judged instead of a finding. Undeclared findings, covered findings and a declaration
  without a reason are judged as before; the inventory run (no option) still judges coverage over every fixture device.
- The repository's Dependabot configuration assigns no one: every assignment sent a mail and nothing read it.

## 0.28.0 (2026-10-13)

Upgrading from 0.27.x widens two checks; a workflow that writes its Node.js matrix as a block list, or whose test jobs
switch on a ref or event condition the check does not know, can get a finding it did not get before.

- `node-matrix` reads the block list form of a matrix (`- 20.x` per line) as well; it passed unchecked before. Items
  count only at or below the key's indentation, so a following `- uses:` step is not read as a matrix entry.
- `release-deploy-gate` reports a job the deploy depends on whose `if:` reads the ref or the event
  (`github.ref`, `github.ref_name`, `github.ref_type`, `github.head_ref`, `github.base_ref`, `github.event_name`) in a
  form it cannot judge — before, only the known spellings of a tag skip were recognised and every other condition
  passed as "runs on tags". Run scripts are not conditions: a step that reads `$GITHUB_REF` decides nothing.
- The package's own repository holds the bar it checks: the test suites are linted and type-checked, an inline
  eslint config has no effect, a warning fails lint, and the npm publish runs in a job that executes no dependency
  script and restores no cache.

## 0.27.0 (2026-10-08)

Upgrading from 0.26.x adds one check; an adapter whose object inventory holds device objects needs a `deviceIds` entry
in `fleet.json`.

- New check `device-id-scheme`: an adapter whose `test/objects.inventory.json` holds objects of type `device` says in
  `fleet.json` where their ids come from — `"deviceIds": "unit"` (hardware with its own unit id: the id is the model and
  the last four characters of that unit id, lower case with hyphens, e.g. `h61be-525f`, and every device object carries
  `native.idScheme: 3` once its id is final) or `{ "userNamed": "<where the user sets the name>" }`. Leaving the entry out
  is a finding, so no adapter falls out of the rule by omission.

## 0.26.0 (2026-10-07)

Upgrading from 0.25.x changes no check; it narrows what the package installs next to.

- Node.js 22 or newer (`engines.node` `>=22`, the floor of the ioBroker stable repository); the package is tested on
  Node.js 22, 24 and 26, the matrix ioBroker adapters run it on. Node.js 20 is no longer tested.
- The `typescript` peer dependency is `>=5.0.0 <7.0.0`. With TypeScript 7.0.2 every check that parses sources throws
  (`ts.ScriptTarget` is undefined: the native compiler ships no JavaScript compiler API); npm now refuses that
  combination at install instead of the checks failing at run time.

## 0.25.0 (2026-10-03)

Upgrading from 0.24.x widens one check; a README or user documentation that states a requirement outside its
requirements section gets a finding.

- `readme-requirements` also reports a requirement stated outside the page's requirements section — a version
  (`Admin >= 8.0.14`, `js-controller 7.2.2 or newer`) or prose (`requires Admin 8`, `needs Node.js 22`) naming the
  platform (admin, js-controller, Node.js) or a dependency of the manifest. A requirement stated twice drifts apart; the
  section is where users look and the only place the check compares. Sub-headings stay inside the section, the
  changelog and the Sentry sentence stay out, and a page without a requirements section is not judged here
  (`ioBroker.shelly` states its requirements only in the changelog).

## 0.24.0 (2026-10-01)

Upgrading from 0.23.x adds two checks and widens one; an adapter that starts instances enabled, builds its device
manager or registers a message handler before `I18n.init`, or whose README does not link its user documentation gets a
finding.

- `instance-enabled` (new): `common.enabled` is `false`. The object schema and js-controller's io-package schema both
  say a new instance starts disabled; an update keeps the setting of an existing instance.
- `i18n-before-messages` (new): `await I18n.init(…)` is the first statement of its function, a device manager is
  constructed after it in the same function, and no constructor registers a `message` handler. js-controller delivers
  messages before `onReady` has finished, dm-utils listens from its constructor on, and `I18n` throws before `init` —
  the order `ioBroker.shelly` uses. Judged only where the adapter uses `I18n`.
- `common-docs` also demands that `README.md` links `docs/<lang>/README.md` of every language in `common.docs`, as the
  ioBroker.repositories README asks.

## 0.23.0 (2026-10-01)

Upgrading from 0.22.x widens one check and makes `typescript` a required peer dependency; an adapter whose user
documentation states a requirement the manifest no longer has gets a finding.

- `readme-requirements` also reads the user documentation (`common.docs` → `docs/<lang>/README.md`). Those pages name
  the same requirements as the README and were not judged at all. On every page the form `<name> <version> or newer` /
  `oder neuer` counts too, and a line with the Sentry sentence ("Error reporting requires js-controller 3.0 or newer")
  is left out — it names the plugin's requirement, not the adapter's. The Node.js statement is read like every other
  one, before the changelog heading only.
- `typescript` is a required peer dependency now. The checks that read the TypeScript syntax tree could, without a
  compiler, only report "could not be parsed" instead of judging. npm installs a missing required peer itself.

## 0.22.0 (2026-09-29)

Upgrading from 0.21.x adds one check to `allChecks` and widens one; an adapter that drops the result of the settings
migration, or whose README states a requirement the manifest no longer has, gets a finding.

- New check `migration-result-used`: the result of `migrateNativeKeys` decides whether the start goes on. The helper
  returns `true` when it wrote the instance object, and js-controller 7.2.2 restarts an instance on every change of its
  instance object — a start that goes on works in a process that is about to be stopped. A call standing as an
  expression statement (awaited or not) or under `void` is a finding; a wrapper that returns the result passes the duty
  to its callers, followed by name up to five wrappers deep.
- `readme-requirements` reads every requirement statement before the changelog heading — a dependency, `>=` or `≥`,
  a version — in any form: bold, list item, running text, without the `ioBroker` prefix and with text after it. Until
  now only `**ioBroker <name> >= x**` and `- ioBroker <name> >= x` at the line end counted, so a line like
  `- admin >= x` stayed green while the manifest asked for more. Each statement is judged on its own; changelog
  entries are history and stay out.
- Measured before the release on thirteen fleet adapters and 14 foreign repositories: three README findings and one
  dropped migration result in the fleet, nothing in the foreign repositories, no finding went away.

## 0.21.0 (2026-09-28)

Upgrading from 0.20.x adds one check to `allChecks`; an adapter that reads a `system.config` field without asking
js-controller for it gets a finding.

- New check `system-config-fields`: a read of `dateFormat`, `isFloatComma`, `language`, `longitude` or `latitude` on
  the adapter needs `useFormatDate: true` in the adapter options. js-controller (`@iobroker/js-controller-adapter`
  7.2.2) copies the five fields from `system.config` only under that option; `systemConfig: true` fills
  `this.systemConfig` from `iobroker.json` instead. Without it the field is `undefined` and the adapter falls back in
  silence. A field the adapter declares or assigns itself is its own and not reported.
- Measured before the release on the sources of twelve fleet adapters and 24 foreign repositories: no finding in the
  fleet; one in a core adapter (`name[this.language || 'en']` with `systemConfig: true` only); none for two foreign
  adapters that keep an own `language` field filled from `system.config`. Proven on the last release of an adapter
  whose value labels stayed English in every system language: its read is reported (two reads on one line are one
  finding).
- `useFormatDate: true` counts only in the adapter options: an object literal in the constructor of a class extending
  `…Adapter`, or in the arguments of `utils.adapter(…)` / `new utils.Adapter(…)`. The same flag in any other object
  does not switch the check off.

## 0.20.0 (2026-09-28)

Upgrading from 0.19.x adds a command and changes no check: `allChecks`, `runChecks` and every finding stay as they
were, a plain `npm test` behaves the same.

- New command `iobroker-adapter-checks values` judges what a user sees in the object tree: the value of every state and
  the labels of its `common.states` list, read from the dumps of an inventory run (objects, states, and the objects of a
  run in a second system language). Five rules: `state-list` (a value outside `common.states` — "Only these values are
  allowed", ioBroker `objectsschema.md`), `label-repeats-key` (a label that only repeats its value, the deprecated array
  form), `label-language` (a label that is not a plain string or stays the same in the second system language; numbers
  and unit symbols do not count as words), `enum-without-list` (a read-only text state whose value is an identifier and
  that has no list), `encoded-value` (raw JSON as text, base64 that decodes to binary data, long hex blocks). Exceptions
  live in `test/readable-values.json`, per datapoint pattern and rule, or per label text under `$sameInEveryLanguage`;
  a stale or unexplained declaration is reported. Exit 0 clean, 1 findings, 2 could not judge.
- Not part of `allChecks`, outside `src/checks/`: it needs the dumps of an inventory run, which a plain test run does
  not produce. Also exported as `iobroker-adapter-checks/values` (`judgeValues`).
- The language rule, proven with a second inventory run in German on hassemu and beszel: both adapters translate their
  labels in that run (`Globale URL`, `Pausiert`), and the rule reports what stays the same — 7 labels in hassemu that
  are names the user gives (`admin.0`, `VIS-2: main`), 30 in beszel that German borrows unchanged (`Online`,
  `Offline`); both belong in the adapter's declaration.
- Measured before the release on the value dumps of twelve adapters (one language; the language rule needs the second
  run of the inventory template): findings in eight — homeconnect 160, yamaha 115, govee-smart 25, beszel 25,
  nut2 23, parcelapp 8, fakeroku 4, homewizard 3; none in ai-usage, hassemu, hueemu, public-holidays. Two base64 false alarms
  of the first draft (a CPU model `Cortex-A72`, a device path `/dev/ttyS0`) are text since the measurement.

## 0.19.0 (2026-09-25)

Upgrading from 0.18.x adds one check and widens three. An adapter that refreshes a manifest object with more than its
name and description, logs the value an error listener receives as text, or hands a kept object to a test through a
local map or list turns red without a code change.

- New check `encrypted-native-write`: a value an adapter writes into an `encryptedNative` setting of its own instance
  object (`extendForeignObject`/`setForeignObject` on `system.adapter.*`) goes through `encrypt()` first, or clears
  it (`null`, `undefined`, `""`). js-controller encrypts these fields only on the admin's save and in `updateConfig()`,
  and decrypts them on every start; a value written in clear text decrypts to garbage. Measured case: a generated TLS
  key stored in clear text, a new certificate on every start, the bridge never served.
- `instance-objects-refresh` also judges the shape of the refresh: the `extendObject` call for a manifest object
  carries `common.name` and `common.desc` only. The object type, `native` and the static shape keys of `common`
  (`type`, `role`, `read`, `write`, `def`, `unit`, `min`, `max`, `step`) belong to the manifest — js-controller
  applies them on every start, and a runtime copy writes an old value back. `states` stays allowed (a device may fill
  it); a spread or a non-literal argument is not judged.
- `caught-value-text` also reads the handler of an `error` listener (`.on("error", …)`, `once`, `addListener`,
  `prependListener`, `prependOnceListener`): its first parameter is a caught value like the one of a `catch` block.
- `read-stub-copy` follows a local map or list the stub fills with kept objects (`store.set(id, obj)`, `list.push(obj)`)
  and then hands out.
- Measured before the release on twelve adapters and the forks of third-party adapters, against 0.18.0:
  `encrypted-native-write` no finding; `instance-objects-refresh` 38 new findings in nine adapters, none in the forks;
  `caught-value-text` six new findings in four adapters and fourteen in five forks (the same defect); `read-stub-copy`
  eight new findings in five adapters, none in the forks; nothing 0.18.0 reported disappears.

## 0.18.0 (2026-09-24)

Upgrading from 0.17.x adds one check and widens one. An adapter that still carries an override written for an older
dependant, or a test stub that hands out a kept object as a member of the object it builds, turns red without a code
change.

- New check `override-below-parent`: an `overrides` entry in `package.json` must not install a dependency below the
  lowest version its dependant declares. Judged from `package-lock.json` (the tree `npm ci` installs), for every
  installed package and every dependency it declares whose name the `overrides` block touches, with node's resolution
  (nested first, then each enclosing `node_modules`). An override that lifts a dependency above the declared range —
  the usual security floor (`esbuild >=0.25.0`) — stays allowed; ranges that are no version range (`npm:`, `file:`,
  URLs, tags) are not judged; with `overrides` but no readable lockfile the check says so. Measured case: mocha 12
  declares `diff ^9.0.0`, and the mocha-11 era entry `"mocha": { "diff": "^8.0.3" }` installed diff 8.0.4.
- `read-stub-copy` also judges the members of an object the stub builds for an object read: `{ common:
this.instanceCommon }` or `{ native: { devices: stored } }` hands out the kept object as shared `common`/`native` just
  like a spread does. A state read is judged as before (its fields are primitives).
- Measured on twelve adapters and the forks of third-party adapters (the twelfth measured right after the tag):
  `override-below-parent` one finding in each of the twelve adapters (the mocha/diff entry), none in the forks (three
  of them carry overrides that lift); `read-stub-copy` eight new findings in five adapters, none in the forks; nothing
  0.17.0 reported disappears.

## 0.17.0 (2026-09-24)

Upgrading from 0.16.x widens one check. An adapter that opens a second fixed port without declaring it turns red
without a code change.

- `listen-port-declaration` reads EVERY listener, not only the first one: each port the code fixes — a number, or a
  name assigned a number anywhere below `src/` (`const SSDP_PORT = 1900`) — must be declared in `listenPorts`, as
  `fixed` or as the manifest value of the entry's key. A shared protocol port (SSDP 1900) is declared with role
  `shared`. A port taken from the settings (`this.config.port`) has no number in the code and is not judged.
- Measured before the release on eleven adapters and the forks of third-party adapters: one new finding (a
  discovery port beside the declared one), none in the forks; nothing 0.16.0 reported disappears.

## 0.16.0 (2026-09-24)

Upgrading from 0.15.x widens one check. An adapter whose error-text helper has the shape 0.15.x accepted turns red
without a code change — the helper form in the check's advice (and in the fleet's `CLAUDE_PATTERNS.md`) passes.

- `error-text-reason` also reports a helper that
  - never tests `typeof … === "function"` (or `case "function":` in a `switch (typeof …)`): a thrown function or
    class has `typeof` "function", not "object", so a primitive branch `typeof err !== "object"` hands it to
    `String()`, which returns the function's whole source text — into the log;
  - reads `message`, `name`, `code` or `cause` outside the protected block of a `try`: the helper runs inside a
    `catch`, any of these can be a getter that throws, and a `message` that is not a string makes
    `text.includes(reason)` throw `TypeError: text.includes is not a function` — the catch block throws a second
    time and the error it was handed never reaches the log. The form that passes wraps the whole body in a `try`
    whose `catch` returns `Object.prototype.toString.call(err)`.
    Both are structural proxies like the existing two; a helper that names every primitive type instead of testing
    "function" is reported although it prints no source.
- Measured before the release on eleven adapters and 23 forks of third-party adapters: two new findings (one per
  rule) in each of the nine adapters that carry a helper, none in the forks; nothing 0.15.1 reported disappears.

## 0.15.1 (2026-09-24)

- `sentry-disclosure`: the notice has to stand before the FIFTH `##` heading, as the repository checker compares
  (`THIRD_H2_HEADER_INDEX = 4`). The maintainer loosened the limit from the third heading on 2026-06-02 (ad84ae6);
  only the constant's name and a trailing comment still say "third". 0.15.0 followed that comment and reported
  READMEs the checker accepts.

## 0.15.0 (2026-09-24)

Upgrading from 0.14.x widens six checks and narrows four false alarms. Measured against 0.14.0 on the fleet: the new
rules raise a finding in four adapters (the Sentry notice position) and one test harness (a shallow copy); nothing
that 0.14.0 reported disappears.

- `stop-instance` also reports a `supportedMessages` object in the manifest that carries no value other than `false`
  (`{ stopInstance: false }`, `{}`): js-controller treats the messagebox as unsupported then
  (`isMessageboxSupported`, packages/adapter/src/lib/adapter/utils.ts), even next to `messagebox: true`, and every
  `sendTo` to the adapter goes nowhere. Delete the key instead of writing `false` into it.
- `instance-objects-refresh` no longer counts a commented-out `extendObject(…)` as the refresh.
- `error-text-helper` / `error-text-reason`: the helper is the function that turns an ERROR into text — it tests
  `instanceof Error` or reads `.message` besides `JSON.stringify` and `Object.prototype.toString.call`. A value
  formatter with the same two calls was taken for the helper (and the real helper reported as its copy).
- `object-rewrite` / `object-delete-drops-state` see a later call inside the same `case` clause of a `switch`.
- `caught-value-text` reports `"text: " + err`, `text += err` and `err.toString()` like `String(err)`.
- `english-only` judges the README as a reader sees it (code blocks, inline code, quotes, image markup and link targets
  stripped, as the repository checker does before E6015); a README line needs two German markers — an umlaut counts as
  one, so a single name ("Jörg") is no German sentence. The marker list carries the unambiguous words of the checker's
  own list (`das`, `der`, `ist`, `nicht`, `und`, …; not `die`, not `mit`). Release notes keep "an umlaut alone".
- `messagebox-repair` reads the TypeScript tree: a type annotation `supportedMessages: { stopInstance?: boolean }` is no
  object write, a log text naming `stopInstance` is no guard; `obj["stopInstance"]` and `"stopInstance" in obj` are.
- `read-stub-copy`: a shallow copy of an OBJECT read (`{ ...kept }`, `Object.assign({}, kept)`) still hands out the
  kept `common`/`native` — reported for object and enum reads; a state's shallow copy stays a copy.
- `listen-port-declaration`: a datagram socket listens once it is bound to a port (`socket.bind(PORT, …)`);
  `createSocket` alone (a sender, bound to port 0 or not at all) is no listener.
- `release-deploy-gate` follows `needs` through intermediate jobs.
- `sentry-disclosure` checks the repository checker's standard: one of its four notice sentences (W6023), placed
  near the top (W6024 — corrected in 0.15.1 to the fifth `##` heading the checker compares against). The Sentry badge and a `## Sentry` heading are no longer required here — a fleet
  convention, not the standard.
- `admin-i18n`: the adapter's own name (`common.titleLang.en`) stays untranslated in every language — hyphens instead of
  spaces count as the name ("Home-Connect-Konto"). Two adapters' mistranslated names left the fixed list.
- Texts that contradicted their sources: `changelog-count` (the cap of 7 is the repository builder's news limit, W1032 —
  not E6006), `node-matrix` (npm only warns with EBADENGINE), `listen-port-declaration` (the admin compares ports via
  `parseInt`), `readme-requirements` (names the direction of a difference). No adapter names in check texts.
- Relative imports of a directory resolve `index.ts` with the platform separator (Windows).

## 0.14.0 (2026-09-23)

Upgrading from 0.13.x adds one check to `allChecks` and widens one. An adapter whose error-text
helper returns an Error's message alone, or that shows a caught value's `.message` anywhere but
through the helper, turns red without a code change.

- New check `error-text-reason` — the repository's error-text helper (the one `error-text-helper`
  names) reads `cause` and `code`. Node's `fetch` rejects every network failure as
  `new TypeError("fetch failed", { cause })` (undici `lib/web/fetch/index.js`): with the message
  alone an unreachable host, a refused port and a dropped socket all log `fetch failed`.
  `http.get` and `net.connect` to `localhost` reject with an `AggregateError` whose message is
  empty and whose `code` is `ECONNREFUSED` — the message alone logs nothing. The helper renders
  the message (its `code` when empty) and one level of `cause`, unless the message already
  contains it: `fetch failed (getaddrinfo ENOTFOUND host)`. Structural proxy; the helper's own
  tests prove the words.
- `caught-value-text` reports a caught value's `.message` shown as text — in a template, a `+`,
  a call or `new` argument (not a test such as `.includes(…)` or `/re/.test(…)`), a `return`, an
  arrow body, an object property or an array element — in every branch, including behind
  `instanceof Error`, unless the same function or catch block reads that value's `.cause`. The
  guard kept `.message` out of the check, so the helper rule alone would not have reached a call
  site that bypasses the helper. A copy taken behind `instanceof Error` is now followed for this
  form only. A variable that takes the message is not followed (documented limit).
- Relative imports are resolved also when the adapter directory is given relative:
  `resolve()` turned the import into an absolute path the sources were not keyed by, and every
  finding that ran through a helper in another file was silently lost.
- Measured before the release (2026-09-23, absolute paths) on eleven adapters: `error-text-reason`
  2 findings in each of nine (the other two carry no helper with the object branch — their
  helpers are judged by `caught-value-text`), the new `.message` form 15 findings in all eleven,
  most of them the `return err.message` inside the helper itself; on twelve forks of
  third-party adapters 40 findings in seven. Each of the 55 read at its source line: every one a
  log line, a thrown or returned text, a UI message or the helper's own return, none a test or
  comparison.

## 0.13.1 (2026-09-17)

- `read-stub-copy` resolved an identifier (`adapter.getObjectAsync = readObject`) through the
  compiler-normalised `source.fileName` instead of the path the sources are keyed by; on Windows
  the two differ (forward slashes against backslashes), the lookup missed and the check crashed.
  The 0.13.0 tag run failed on its Windows leg, nothing was published; 0.13.1 is the same check
  with the lookup keyed by the listed path.

## 0.13.0 (2026-09-17)

Upgrading from 0.12.x adds one check to `allChecks`. An adapter whose test harness answers a
read method with the stored object itself turns red without a code change.

- New check `read-stub-copy` — a stub of an adapter read method (`getObject`,
  `getForeignObject`, `getForeignObjects`, `getState`, `getForeignState`, `getStates`,
  `getEnums`, `getObjectView`, `getObjectList`, `getAdapterObjects`, each with its `Async`
  twin) answers with a copy, never with the object it keeps. Judged in the test sources
  (`src/**/*.test.ts` and everything below `test/`): a property, method or class field, an
  assignment `adapter.getObjectAsync = …`, `vi.fn(impl)`, `.mockImplementation(impl)` and
  `vi.spyOn(adapter, "getObjectAsync").mockResolvedValue(x)`; the answer is followed through
  `Promise.resolve`, `await`, `??`, `||`, `?:` and variables declared in the stub. A lookup
  (`store.get(id)`, `objects[id]`), a member the harness keeps (`this.instanceObject`) or a
  variable declared outside the stub is reported; an object literal, `structuredClone(…)`,
  `JSON.parse(JSON.stringify(…))`, any other call, `null` and `undefined` are values the call
  builds. A callback-form name (`getStates`, `getObject`) is judged only next to another adapter
  member or on a receiver called `adapter`/`this` — `date-holidays` fakes carry `getStates(country)`.
  Measured on eleven adapters: 37 findings in ten (hassemu 10, govee-smart 8, homeconnect 4,
  public-holidays 4, yamaha 4, beszel 2, nut2 2, fakeroku 1, homewizard 1, parcelapp 1; ai-usage
  0). Background: js-controller answers every read with a fresh value; with a shared reference a
  change the code makes on what it read is in the store before any write, so no test can tell a
  missing write from a done one (hassemu 2026-09-17, v1.45.0).

## 0.12.0 (2026-09-17)

Upgrading from 0.11.x adds three checks to `allChecks` and widens one. An adapter that keeps a
second error-text helper in its Admin component, deletes a state next to its object, or drops a
promise with `void` whose callee lets an `await` escape its try/catch turns red without a code
change; `caught-value-text` now also sees a copy of the caught value and the `reason` of a
rejected `Promise.allSettled` result.

- New check `error-text-helper` — the function that turns a thrown value into text exists once
  per repository: every function below `src/` and `src-admin/src/` whose body calls both
  `JSON.stringify(…)` and `Object.prototype.toString.call(…)` is that helper; the first one under
  `src/` is the repository's, every further one is reported with the first's location. Measured
  on twelve adapters: one finding (an Admin copy that explained itself with a build limitation
  `dts: false` removes); a second adapter had removed its copy the same morning.
- New check `object-delete-drops-state` — `delState`/`delForeignState` (or the `Async` twins)
  right before or after `delObject`/`delForeignObject` of the same id on the adapter, on the same
  path through a function (either order; a `return` between them ends the path). js-controller
  deletes the value of a state object together with the object (`_delForeignObject` →
  `delForeignState`, plus the enum memberships — measured on 7.2.2 and back to the 2019
  `lib/adapter.js`). Measured on twelve adapters: none today, two the day before (removed by the
  adapter that reported it); the shape lives on in `ioBroker.javascript` (`delStateAsync` before
  `delObjectAsync`, twice).
- New check `fire-and-forget-rejection` — a promise dropped with `void` has a receiver for its
  rejection. The callee (a method of the enclosing class, a function of the file or behind a
  relative import, an immediately invoked arrow, also bound) is followed and its body read: an
  `await`, a `for await`, a `yield`, a `throw`, a returned promise or a call of an own sync helper
  that throws, outside a try/catch of that body — before the `try`, after the `catch`, inside a
  `try` without catch clause, as a rethrow in the catch clause, or in a body without any — is
  reported once per callee, at that statement, naming every call site. An awaited or returned
  call is followed too: an own function whose body is one try/catch cannot reject, a chain with
  its own `.catch(…)` cannot, `Promise.resolve(…)` and `Promise.allSettled(…)` never do. A
  `.then(…)` chain without `.catch(…)` (or a two-argument `.then`) is reported when its root or
  a then-callback can reject. A callee the check cannot resolve — an adapter-core method such as
  `setState`, a library call — is not judged, nor is a synchronous call it cannot resolve inside
  a body (a logger, `Object.keys`): a rule that counts every call reports `this.log.debug(…)`
  before the try, measured as twelve such findings on the fleet. Below `src/` only; an Admin
  component's dropped promise does not stop an instance. Measured on twelve adapters: two
  findings (an own function without try/catch awaiting a state write, twice); seven in
  `ioBroker.javascript`.
- `caught-value-text` follows a copy of the caught value — `const err = error as Error` (also
  `<Error>error`, `error!`, parentheses) and a plain `const copy = error` — under the new name,
  so `err.message` off a cast copy is the cast form, and `String(copy)` the String form; a copy
  taken where a guard already proves an Error or rules an object out is not followed. It also
  follows the results of `Promise.allSettled(…)` — the awaited list, or the parameter of its
  `.then(…)` callback — through `for (const r of results)` and the element callbacks (`forEach`,
  `map`, `filter`, `find`, `some`, `every`, `flatMap`) to `r.reason`, which is rendered like a
  caught value, with the same guards (`typeof r.reason === "string"`) and the same helper
  following. Measured on the adapter that reported both gaps: 42 findings against the 37 of
  0.11.2 — four cast copies and one `String(r.reason)` in a shutdown chain, exactly the five
  it had found by hand.
- Internal: the function resolution the AST checks share (`this.method`, a function of the file,
  a relative import, `.bind(…)`) moved from `caught-value-text` into `src/sources.ts`
  (`FunctionResolver`, `parseSources`); no exported API changed.

## 0.11.2 (2026-09-17)

0.11.1 did not reach npm either: on the windows leg the finding text of `caught-value-text` named
the call site by cutting the path at `/src/` — with backslashes it carried the absolute path,
and two unit tests caught it. The call site is now named through `repoPath`, like every other
finding. 0.11.2 is the release of the check described under 0.11.0; no rule changed.

## 0.11.1 (2026-09-17)

0.11.0 never reached npm: the windows leg of its release run failed on a platform-dependent unit
test of `listSourceFiles` (the walker returns backslashes there, the test compared against
forward slashes). 0.11.1 is the same package with that test fixed — no check changed.

## 0.11.0 (2026-09-17)

Upgrading from 0.10.x adds one check to `allChecks`. An adapter that turns a caught value into text
with `String(err)`, `${err}`, `(err as Error).message` or a bare `JSON.stringify(err)` turns red
without a code change; the fix is one helper that handles every thrown value, and every catch site
routed through it.

- New check `caught-value-text` — a caught value (the variable of a `catch` clause, the parameter
  of a `.catch(…)` or `.then(…, …)` rejection handler, and every parameter such a value is passed
  to — a helper in the same file or behind a relative import, a class method, a bound function)
  rendered with `String()`, inside a template literal, read as `(… as Error).message` /
  `(<Error>…).message`, or passed to `JSON.stringify` outside a try/catch of the same function.
  Judged below `src/` and, for an Admin 8 component, below `src-admin/src/` (`.ts` and `.tsx`).
  A rendering is accepted where the value cannot be an object: on a branch of `typeof err !==
"object"`, `typeof err === "string"` (any primitive name), `err === null`/`undefined`, `!err`,
  `err instanceof Error` (any `…Error`/`…Exception` class), combined with `&&`/`||`/`!`, and after
  an early `return`/`throw` behind such a guard — the three helper forms the fleet carries pass
  unchanged. The inline `err instanceof Error ? err.message : String(err)` is the finding it was
  built for: its else branch renders a thrown plain object as `[object Object]`. Judged with the
  adapter's own `typescript`; without a loadable compiler the check reports that instead of
  staying silent. Measured before the release: 62 findings in 9 of 12 fleet adapters (hassemu 37,
  yamaha 10, fakeroku 4, hueemu 4, homewizard 2, nut2 2, ai-usage 1, govee-smart 1 in
  `src-admin/`, public-holidays 1); in the six foreign adapters with TypeScript sources 105
  (hm-rpc 57 — every one the cast form of the create-adapter template's `onUnload` —, devices 22,
  javascript 13, influxdb 6, harmony 5, lgtv 2; seven JavaScript-only adapters are not judged),
  plus 126 in four non-adapter repositories (zigbee-herdsman-converters 121, @iobroker/testing 3,
  legacy-testing 1, adapter-react-v5 1). 22 of the fleet findings and 11 of the foreign ones were read
  in context, all true; one false positive met on the way (a helper whose object branch is a try/catch
  that returns on both arms) was closed before the release.

## 0.10.0 (2026-09-16)

Upgrading from 0.9.x adds one check to `allChecks`. An adapter that calls a method its installed
`@iobroker/types` marks `@deprecated` turns red without a code change; the fix is the method the tag
names (`setState` for `setStateAsync`, `extendObject` for `extendObjectAsync`, `delObject` for
`deleteState`, …) — and the test doubles that stub the old name move with it.

- New check `deprecated-adapter-methods` — a call on the adapter (`this` in a class that extends
  `…Adapter`, `adapter`, `….adapter`) to a method whose declaration in the INSTALLED
  `@iobroker/types` (`node_modules/@iobroker/types/build/*.d.ts`) carries `@deprecated`, reported
  with the tag's advice and the package version. The list is derived, never copied: for 7.2.2 that
  is `setStateAsync`, `extendObjectAsync`, `setObjectAsync`, `setForeignObjectAsync`,
  `createState`/`createChannel`/`createDevice`, `deleteState`/`deleteChannel`/`deleteDevice` and
  their `…Async` twins; an adapter on 7.0.7 gets the 7.0.7 list. A library class with its own
  `createState` method is not reported (the receiver decides); a tag's text ends at the line end or
  the comment end, whichever comes first, so a tag closed on its own line is never pinned to the next
  method. Silent without `node_modules/@iobroker/types` (nothing to derive from); without a loadable
  `typescript` the check reports that instead of staying silent. Measured before the release: 50
  findings in 5 of 12 fleet adapters (homewizard 26, public-holidays 17, hueemu 5, beszel 1,
  yamaha 1), 42 in 4 of 13 foreign adapters, all true for their installed version.

## 0.9.0 (2026-09-16)

Upgrading from 0.8.x adds one check to `allChecks`. It parses `src/**/*.ts` with the adapter's own
`typescript` (declared as an optional peer dependency; every TypeScript adapter carries it). An
adapter that rewrites an object by delete + create, or writes one whole with `setObject(Async)`,
turns red without a code change. Fix the finding, or leave the check out with a written reason (see
README, Options).

- New check `object-rewrite` — two findings. (1) A delete of an object (`delObject`,
  `delObjectAsync`, `delForeignObject`, `delForeignObjectAsync`) followed on the same path through
  the function by a create or write of the same first argument on the same receiver
  (`setObjectNotExists`, `extendObject`, `setObject`, `setForeignObject` and their relatives): a
  `return`, `throw`, `break` or `continue` between them ends the path (an orphan cleanup that
  returns is not paired with a create in a later branch), a `try` around the delete does not. Measured
  on `@iobroker/js-controller-adapter` 7.2.2: `_delForeignObject` deletes the object, then calls
  `delForeignState` for a state (the value is gone) and `removeIdFromAllEnums` (the user's room and
  function assignments are gone) — nothing the recreate writes brings them back. (2) A whole-object
  write with `setObject` or `setObjectAsync` on the adapter itself (`this` in a class that extends
  `…Adapter`, `adapter`, `….adapter`): the repository checker refuses `setObject` (S5054), and
  `setObjectAsync` is the same call, deprecated in `@iobroker/types` 7.2.2 and merely unseen by the
  checker's method list. The form the check asks for when a key has to go: read the object, remove
  the key from the copy, `setForeignObject(fullId, copy)` — one write, value and enums untouched. A
  move (delete of one id, create of another) and a plain delete are not judged; without a loadable
  `typescript` the check reports that instead of staying silent. Measured before the release: 4
  findings in 4 of 12 fleet adapters (hassemu `src/lib/object-repair.ts:43`, yamaha
  `src/main.ts:1035` — the delete pair; hueemu `src/main.ts:700`, homewizard
  `src/lib/state-manager.ts:1042` — `setObjectAsync`), every one a true rewrite of a state object;
  11 in 3 of 13 foreign adapters, all whole-object writes.
- New helper `adapter-api` (internal): the method calls of a source file with receiver, adapter
  detection, arguments and line, plus the same-path walk the delete pair uses; `typescript` is loaded
  through `createRequire` from the package's install location, i.e. the adapter's copy.

## 0.8.0 (2026-09-16)

Upgrading from 0.7.x adds one check to `allChecks`: a test file or fixture that replaces `fetch`
and answers with an object that only imitates a `Response` turns red without a code change. Fix the
finding (`new Response(body, { status, headers })` — global in Node ≥ 18, also inside a `.cjs`
fixture), or leave the check out with a written reason (see README, Options).

- New check `fetch-stub-response` — judged are `src/**/*.test.ts` and every script below `test/`:
  a file that stubs `fetch` (`vi.stubGlobal("fetch", …)`, `globalThis.fetch = …`,
  `vi.spyOn(globalThis, "fetch")`) and contains an object literal with a function-valued `json` or
  `text` member is reported at that member. Measured on ioBroker.ai-usage (2026-09-16): the unit
  test and the inventory fixture answered `fetch` with `{ ok, status, json: () => …, text: () => … }`
  — no `body`, no `headers`, no `clone()`; when the adapter started to read the body as a stream,
  every provider returned an empty string and the inventory run failed while the fixture looked
  healthy, and the unit test had reported the size-cap path as tested without ever reaching it.
  Measured before the release: 3 findings in one of 12 fleet adapters (homeconnect, three literals
  in `src/lib/http.test.ts`), 0 in 13 foreign adapters; data fields (`text: "hello"`), files that
  stub something else, comments, production sources and `.d.ts` files are not reported.

## 0.7.1 (2026-09-16)

No new check. `messagebox-repair` now sees all three write forms a repair takes: the object literal
handed to `extendObject` (`supportedMessages: null`), an assignment into a patch object
(`common.supportedMessages = null`) and `delete obj.common.supportedMessages` before a full-object
write. Until now only the literal counted as a write — an adapter using one of the other two forms was
never judged, so an object written by assignment (`common.supportedMessages = { stopInstance: false }`)
and a `stopInstance` guard next to a `delete` stayed silent, and a device-manager adapter deleting its
key by assignment or `delete` was not reported either. Comparisons (`===`, `==`) are not writes.
Measured before the release: 0 findings across 12 fleet adapters and 13 foreign adapters, the two
prepared defects (assignment object, delete with a `stopInstance` guard) are reported with their line.

## 0.7.0 (2026-09-15)

Upgrading from 0.6.0 adds one check to `allChecks`: an adapter that opens a socket without declaring
its ports, or that declares them in a way the admin cannot read, turns red without a code change.
Fix the finding, or leave the check out with a written reason (see README, Options).

- New check `listen-port-declaration` — the admin's port-conflict check ("Port is already used by
  X") only sees instances on the same host that carry both `native.port` and `native.bind`
  (measured on the 801 adapters of the official repository: 145 declare the port, 38 also the
  bind). An adapter that opens a socket (`createServer`, `listen`, `createSocket` below `src/`,
  comments ignored) declares every port in its `fleet.json` under `listenPorts`
  (`{key, protocol: tcp|udp, role: primary|secondary|shared|perDevice, fixed?}`, exactly one
  `primary`); the check then holds manifest and settings form to it: `native.port` a number
  (equal to `fixed` when set), `native.bind` the only listen-address key (`bindAddress` and `BIND`
  are reported), the port field of type `port` with `min`/`max` — disabled and pinned to
  `min = max` when the protocol fixes the port, because the jsonConfig schema allows no
  `readOnly` there — and the `bind` field an `ip` field with `listenOnAllPorts`; without a field
  the manifest's bind must be `0.0.0.0`. Shared ports (SSDP 1900) must not use the key `port`: the
  admin compares numbers only and would warn every UPnP user. A client adapter carrying
  `native.bind` is reported too — its `native.port` is the port of the peer, and the admin would
  name it as the holder. An adapter without a socket and without a declaration is not judged.

## 0.6.0 (2026-09-14)

Upgrading from 0.5.0 adds three checks to `allChecks`: an adapter without complete user
documentation under `common.docs`, with a manifest object that reachable code never refreshes,
or with a `supportedMessages` repair that shuts its own messagebox turns red without a code
change. Fix the finding, or leave a check out with a written reason (see README, Options).

- New check `common-docs` — `common.docs` links the pages the ioBroker documentation portal
  shows: both `en` and `de`, `docs/<lang>/README.md` first (changelog, logo and badges land
  there), every linked file exists, no page in `docs/<lang>/` is left unlinked (it would be
  invisible), and both languages carry the same chapters.
- New check `instance-objects-refresh` — every `instanceObjects` entry is refreshed with
  `extendObject("<id>", …)` below `src/`, from a method that is itself called. js-controller
  applies the manifest on every start but preserves `common.name` (measured on 7.2.2): a renamed
  object reaches new installations only. The second half is measured, not theoretical —
  dropping just the call line from `onReady` leaves method and call in place, lint and tsc stay
  green, and no installation is reached. Findings for a dead method point at the file and line
  of the call; an adapter without TypeScript sources below `src/` is not judged.
- New check `messagebox-repair` — an adapter repairing `common.supportedMessages` must write
  `null` (deletes the key; an object keeps it and shuts the box) and trigger on the key existing
  at all (a guard on `stopInstance` never matches its own written state). Measured on
  js-controller 7.2.2: `{stopInstance: false}` → no message arrives. An adapter whose manifest
  declares a real entry (`deviceManager: true`) is judged the other way round — deleting the
  key would switch its box off. Comments are removed before searching; the trigger rule applies
  only where the adapter writes the key, so an adapter that merely reads the field or handles a
  `stopInstance` message is left alone. Every occurrence is reported with its line.
- Test: every file in `src/checks/` is wired into `allChecks` under its file name as id — a
  check that exists but is not exported never runs in any adapter.

## 0.5.0 (2026-09-08)

Upgrading from 0.4.0 adds three checks to `allChecks`: a repository without issue forms,
without a first-reply workflow, or with a tag-only deploy that skips its tests turns red
without a code change. Add the forms/workflow, or leave a check out with a written reason
(see README, Options).

- New check `issue-forms` — every new report goes through a form: at least one issue form
  (`name:` + `body:`), a `config.yml` with `blank_issues_enabled: false`, and no legacy
  Markdown template beside the forms (GitHub offers it as a second, unguided entry).
- New check `first-reply-workflow` — a workflow reacts to `issues: opened`, so the fixed
  questions are asked immediately and a report against an outdated version is flagged before
  a human reads it. Repositories of a centrally managed organisation
  (`iobroker-community-adapters`) are left alone: their workflows are the organisation's.
- New check `release-deploy-gate` — a tag-triggered deploy whose test jobs skip their steps
  on tags must wait for the branch run of the same commit (`actions/github-script` +
  `listWorkflowRuns`, with `actions: read`). Without that the dependencies are green because
  they were skipped, and the release publishes a tree nobody tested. The standard form (tests
  run on the tag as well) passes untouched.
- Changed: `node-matrix` reads the workflow with comments removed — a commented-out
  `node-version:` line no longer counts as a matrix entry (the check can only get quieter).

## 0.4.0 (2026-09-04)

- New check `stop-instance` — `common.supportedMessages.stopInstance` in the manifest. With
  the entry present the host kills the process on shutdown instead of asking it to stop, so
  `onUnload` never runs and every write meant for shutdown is dead code. Measured against
  js-controller 7.2.2: `terminated due to SIGKILL` instead of `ADAPTER_REQUESTED_TERMINATION`.
  What the user sees: devices stay green in the tree while the instance is off. `deviceManager`
  under the same key stays allowed.
- New check `sentry-disclosure` — an adapter that ships the Sentry plugin has to say so in its
  README, with the badge in the header and a `## Sentry` section. Conditional: without the
  plugin the check stays silent.
- New check `error-text-selfstate` — a reason text next to an `info.error` write that merely
  restates the adapter's own run state. It occupies the slot where the real cause belongs, and
  the user already sees that the instance is off.
- `admin-i18n` also compares the key sets: english is the reference, so a key missing from one
  language or existing only outside english is reported. Each file on its own looked fine
  before, which is exactly why a forgotten translation or a leftover key went unnoticed.

## 0.3.0 (2026-08-23)

- New check `local-artifacts` — a local artifact sitting in the repository root that no
  .gitignore rule covers. Reported for `node_modules`, `.dev-server`, `coverage` and
  `.env`, and only once the artifact actually exists, so a repository that never runs the
  tool creating it is never asked to ignore it. Written after a throwaway dev-server
  profile reached a public adapter repository, developer hostname included, because that
  one .gitignore lacked the entry the sibling repositories had.

## 0.2.1 (2026-08-22)

- `admin-i18n` reports five more machine mistranslations. The python original carried
  nine, the first port only four: `Lüszel`, `Stall` (English "stall" as the German barn)
  and an adapter name that a translation service translated — `Paketapp`, `paquetapp`,
  `paccoapp`. Matched case-sensitively, so `Install` is not read as `Stall`.

## 0.2.0 (2026-08-22)

- New check `admin-i18n` — compares the translatable texts of the settings page against
  the shipped language files. Reports missing languages, missing individual texts, both
  i18n layouts side by side, a manifest naming the wrong dialect, and four machine
  mistranslations.
- New check `readme-requirements` — reports a README that promises an older js-controller,
  admin or Node than the adapter actually requires.
- New check `english-only` — German prose in the README or in `common.news[*].en`. Link
  lines are exempt: a wiki page title may be German without the sentence being German.
- New check `changelog-style` — release notes that name build tools, test runners or
  internal identifiers.
- `Check.run()` takes a second parameter: `run(adapterDir, options?)`. Optional, existing
  calls keep working.
- New option `maxChangelogLineLength`, off by default. ioBroker has no line-length rule —
  the repository checker counts entries, not characters — so the package does not impose
  one.
- Findings report paths with forward slashes on every platform, Windows included.

## 0.1.0 (2026-08-22)

First release with four checks: `switch-default`, `changelog-count`, `node-matrix` and
`secret-fields`.
