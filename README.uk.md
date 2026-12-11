# @warpgogol/forge-typescript

Українська | [English](README.md)

Forge first-party TypeScript stack plugin: профіль `forge-typescript/typescript` і шість валідаторів TypeScript-управління для робочих просторів під керуванням Forge.

> Розроблено у [Warpgogol](https://warpgogol.com) · Опубліковано як open source.

---

## Що робить цей пакет

Це плагін Forge, а не самостійний runtime і не старий плагін Werkstatt. Forge завантажує його через `forge.plugin.yaml`, коли проєкт декларує плагін у своєму керованому замкненні залежностей.

Пакет містить:

- профіль `forge-typescript/typescript` для нових TypeScript-робочих просторів;
- шість скомпільованих командних модулів Forge SDK з валідаторами TS-001..006;
- маніфест плагіна для Forge plugin loader.

---

## Встановлення

Встановлюйте разом із Forge у керованому робочому просторі:

```sh
pnpm add -D @warpgogol/forge @warpgogol/forge-typescript
```

Типовий `forge.yaml` декларує npm-пакет плагіна:

```yaml
plugins:
  - "@warpgogol/forge-typescript"
```

Для нового проєкту краще використовувати кваліфікований профіль замість ручного складання робочого простору:

```sh
mkdir my-ts-project
cd my-ts-project
pnpm dlx @warpgogol/forge@latest create --in-place --profile forge-typescript/typescript
```

---

## Валідатори

| Команда | Інваріант | Що перевіряє |
| --- | --- | --- |
| `ts.tsconfig.validate` | TS-001 | `tsconfig.base.json` існує, має strict compiler settings і узгоджену пару module/moduleResolution |
| `ts.import.boundaries.validate` | TS-002 | заборонені перетини меж імпорту у workspace відсутні |
| `ts.phantom.deps.validate` | TS-003 | імпортовані пакети декларовані в metadata власного package |
| `ts.package.exports.validate` | TS-004 | entries у package exports вказують на реальні файли |
| `ts.strict.mode.validate` | TS-005 | non-test source дотримується strict-mode конвенцій |
| `ts.barrel.validate` | TS-006 | barrel exports не expose Node-only modules без explicit subpath exports |

У business control plane ці product-shaped команди виконуються через root-owned Forge runtime із явним product target, наприклад:

```sh
forge ts.tsconfig.validate --product <product-id> --json
```

У session-mode checkout продукту ту саму команду запускають через керований Forge виклик продукту без `--product`.

---

## Stack profile

`forge-typescript/typescript` створює strict TypeScript monorepo workbench: pnpm workspace, strict compiler baseline, validation bindings і governance hooks під власністю Forge. Точну resolved-версію плагіна записує `forge create`; далі steady-state resolution береться з lockfile споживача.

---

## Репозиторій і публікація

Канонічне джерело живе в Forge product monorepo у `packages/forge-typescript`. Цей standalone repository є керованим publication mirror, згенерованим repo-extract. Не редагуйте generated mirror content як source authority.

GitHub Actions CI збирає, typecheck-ить і публікує пакет з npm provenance. Publication repository — [syrokomskyi/forge-typescript](https://github.com/syrokomskyi/forge-typescript); історична назва `werkstatt-typescript` залишається лише як redirected GitHub history.

---

## Ліцензія

Apache-2.0
