# faker-br Fork Analysis & Suggestions

**Fork:** EmersonBraun/faker-br  
**Upstream:** tamnil/faker-br  
**Analysis Date:** 2026-02-28  
**Upstream last push:** 2025-07-16  
**Fork last push:** 2021-02-09 (approximately 4 years behind upstream)

---

## 1. Upstream Open Issues Summary

As of the analysis date, the upstream repository (`tamnil/faker-br`) has **13 open issues**. Below is a categorized breakdown.

### 1.1 Feature Requests

| # | Title | Priority | Difficulty |
|---|-------|----------|------------|
| #25 | Add TypeScript typings (`@types/faker-br`) | High | Medium |
| #13 | Is there a DefinitelyTyped for this repository? | High | Medium |

**Analysis:**  
Both issues request TypeScript type definitions. This is the most impactful open feature request. The library currently ships no `.d.ts` files, making it a pain point for TypeScript-based projects. The community workaround is to fall back to `@types/faker` (for the base Faker.js), which misses all `br.*` extensions entirely.

### 1.2 Bug Reports

| # | Title | Priority | Difficulty |
|---|-------|----------|------------|
| #12 | Cannot find module 'lodash' when running CLI globally | High | Easy |
| #24 | fix(locale): country name "Holanda" should be "Países Baixos" | Low | Trivial |

**Analysis:**  
Issue #12 is a real bug: `lodash` is listed under `devDependencies` but the CLI (`cli.js`) and some internal modules depend on it at runtime. When the package is installed globally (`npm i -g faker-br`), `devDependencies` are not installed, causing the crash. The fix is to move `lodash` to `dependencies`.

Issue #24 is a data quality correction — the official Portuguese name for the Netherlands is "Países Baixos", not "Holanda" (which is a colloquial/historical term).

### 1.3 Security / Dependency Updates (Dependabot PRs as Issues)

| # | Package | Old Version | Fixed Version | CVE / Risk |
|---|---------|-------------|---------------|------------|
| #23 | qs | 6.5.2 | 6.5.3 | Prototype pollution (`__proto__` key parse) |
| #22 | decode-uri-component | 0.2.0 | 0.2.2 | Prototype pollution |
| #20 | moment | 2.23.0 | 2.29.4 | ReDoS in `preprocessRFC2822` regex |
| #19 | copy-props | 2.0.4 | 2.0.5 | Prototype pollution |
| #18 | shell-quote | 1.7.2 | 1.7.3 | Shell metacharacter escape bypass (CVE-2021-42740) |
| #16 | ajv | 6.12.2 | 6.12.6 | Performance / uri validation fix |
| #15 | pathval | 1.1.0 | 1.1.1 | Prototype pollution |
| #14 | cached-path-relative | 1.0.2 | 1.1.0 | Maintenance bump |
| #10 | lodash | 4.17.20 | 4.17.21 | Prototype pollution (CVE-2021-23337) |

**Analysis:**  
Nine of the thirteen open issues are Dependabot security bumps that have never been merged. Most involve prototype pollution vulnerabilities in transitive build tooling. While many of these are `devDependencies` (only affecting the development/build environment, not end users), they create noise and signal poor maintenance hygiene. The `lodash` issue (#10) is the most critical because lodash is used at runtime.

---

## 2. Implementation Plans

### 2.1 Plan: Fix the `lodash` runtime dependency (Issue #12)

**Difficulty:** Easy  
**Impact:** High (CLI is broken for global installs)

Move `lodash` from `devDependencies` to `dependencies` in `package.json`:

```json
// package.json — BEFORE
"devDependencies": {
  "lodash": "^4.17.20",
  ...
}

// package.json — AFTER
"dependencies": {
  "lodash": "^4.17.21"
},
"devDependencies": {
  ...
}
```

Additionally, consider whether lodash is even needed. Modern JavaScript (ES2020+) covers most lodash utilities natively. Removing lodash entirely would reduce the install footprint:

```js
// Instead of: const _ = require('lodash'); _.sample(arr)
// Use:         arr[Math.floor(Math.random() * arr.length)]

// Instead of: _.merge(a, b)
// Use:         Object.assign({}, a, b)  or  { ...a, ...b }
```

### 2.2 Plan: Add TypeScript Typings (Issues #13, #25)

**Difficulty:** Medium  
**Impact:** High

Create a `index.d.ts` file at the package root and register it in `package.json`.

**Step 1 — Register in package.json:**
```json
{
  "main": "index.js",
  "types": "index.d.ts"
}
```

**Step 2 — Create `index.d.ts`:**
```typescript
import * as Faker from 'faker';

interface BrCpfOptions {
  format?: boolean;
}

interface BrCnpjOptions {
  format?: boolean;
}

interface FakerBr extends Faker.FakerStatic {
  br: {
    cpf(opts?: BrCpfOptions): string;
    cnpj(opts?: BrCnpjOptions): string;
    rg(opts?: { format?: boolean }): string;
    credit_card(): string;
    pix(opts?: PixOptions): string;        // proposed new feature
    cep(opts?: { format?: boolean }): string; // proposed new feature
    phone(opts?: PhoneOptions): string;    // proposed new feature
  };
}

interface PixOptions {
  type?: 'cpf' | 'cnpj' | 'email' | 'phone' | 'random';
}

interface PhoneOptions {
  format?: 'landline' | 'mobile' | 'both';
  ddd?: string;
}

declare const faker: FakerBr;
export = faker;
```

**Step 3 — Publish to DefinitelyTyped (long term):**  
Submit a PR to [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) under `types/faker-br/` if the package maintainer prefers not to bundle types.

### 2.3 Plan: Fix Country Name (Issue #24)

**Difficulty:** Trivial  
**Impact:** Low (data quality)

Find the locale file containing "Holanda" and replace it:

```bash
grep -r "Holanda" lib/locales/
```

Expected location: `lib/locales/pt_BR/address/country.js` or similar.

```js
// BEFORE
"Holanda",

// AFTER
"Países Baixos",
```

### 2.4 Plan: Resolve All Dependabot Security Issues

**Difficulty:** Easy  
**Impact:** Medium (build hygiene, CI health)

```bash
npm audit fix
# Review remaining issues manually:
npm audit
```

For the `moment` dependency specifically, consider migrating away from it entirely, as `moment` is in maintenance mode. Use native `Date` or the much lighter `date-fns` or `dayjs`:

```bash
npm uninstall moment
npm install dayjs --save-dev
```

---

## 3. General Maintenance Suggestions for the Fork

### 3.1 Sync with Upstream

The fork (`EmersonBraun/faker-br`) is approximately 4 years behind the upstream (`tamnil/faker-br`). The upstream has had active development through at least 2025. To re-sync:

```bash
git remote add upstream https://github.com/tamnil/faker-br.git
git fetch upstream
git checkout master
git merge upstream/master
# Resolve any conflicts, then push
git push origin master
```

### 3.2 Upgrade to Faker.js v8+ Compatibility

The current codebase targets Faker.js v4.x. The Faker.js ecosystem has changed significantly:

- `faker` (Marak's original) was abandoned/deleted in 2022.
- The community fork `@faker-js/faker` is now the standard, on v8+/v9+.
- `faker-br` currently depends on the old `faker` package.

**Migration plan:**

```bash
npm uninstall faker
npm install @faker-js/faker
```

Update `index.js` to use the new import style:

```js
// BEFORE (Faker.js v4 style)
const faker = require('faker');
require('./lib/locales')(faker);

// AFTER (@faker-js/faker v8+ style)
const { faker } = require('@faker-js/faker');
// Register pt_BR locale
faker.locale = 'pt_BR';  // or use faker.setLocale('pt_BR') in v8+
```

Note: `@faker-js/faker` v8+ has built-in `pt_BR` locale support for many fields, so overlap should be audited before migrating.

### 3.3 New Brazilian Data Generators

The following generators are commonly needed in Brazilian software development but are missing from the library:

#### 3.3.1 PIX Key Generator

PIX is Brazil's instant payment system (launched November 2020). Applications need to generate test PIX keys in all four formats:

```js
// lib/locales/pt_BR/br/pix.js
const { cpf } = require('./cpf');
const { cnpj } = require('./cnpj');

function pix(opts = {}) {
  const type = opts.type || faker.helpers.arrayElement(['cpf', 'cnpj', 'email', 'phone', 'random']);

  switch (type) {
    case 'cpf':
      return cpf({ format: false });

    case 'cnpj':
      return cnpj({ format: false });

    case 'email':
      return faker.internet.email();

    case 'phone':
      // PIX phone keys must be in E.164 format: +55DDDNUMBER
      const ddd = faker.helpers.arrayElement(['11','21','31','41','51','61','71','81','85','91']);
      const number = '9' + faker.string.numeric(8);
      return `+55${ddd}${number}`;

    case 'random':
      // EVP (Chave Aleatória): 32-character UUID-based key
      return faker.string.uuid();
  }
}

module.exports = { pix };
```

#### 3.3.2 CEP (Brazilian Zip Code) Generator

```js
// lib/locales/pt_BR/br/cep.js

// Brazilian CEPs follow the pattern NNNNN-NNN
// First 5 digits indicate the region (range varies by state)
const STATE_CEP_RANGES = {
  SP: [1000000, 19999999],
  RJ: [20000000, 28999999],
  ES: [29000000, 29999999],
  MG: [30000000, 39999999],
  BA: [40000000, 48999999],
  SE: [49000000, 49999999],
  PE: [50000000, 56999999],
  AL: [57000000, 57999999],
  PB: [58000000, 58999999],
  RN: [59000000, 59999999],
  CE: [60000000, 63999999],
  PI: [64000000, 64999999],
  MA: [65000000, 65999999],
  PA: [66000000, 68899999],
  AP: [68900000, 68999999],
  AM: [69000000, 69299999],
  RR: [69300000, 69399999],
  AC: [69900000, 69999999],
  DF: [70000000, 73699999],
  GO: [73700000, 76799999],
  TO: [77000000, 77999999],
  MT: [78000000, 78899999],
  RO: [78900000, 78999999],
  MS: [79000000, 79999999],
  PR: [80000000, 87999999],
  SC: [88000000, 89999999],
  RS: [90000000, 99999999],
};

function cep(opts = {}) {
  let raw;
  if (opts.state && STATE_CEP_RANGES[opts.state]) {
    const [min, max] = STATE_CEP_RANGES[opts.state];
    raw = String(min + Math.floor(Math.random() * (max - min))).padStart(8, '0');
  } else {
    raw = String(Math.floor(Math.random() * 90000000) + 10000000);
  }
  return opts.format === false ? raw : `${raw.slice(0, 5)}-${raw.slice(5)}`;
}

module.exports = { cep, STATE_CEP_RANGES };
```

#### 3.3.3 Brazilian Phone Number Generator (Updated)

The current phone number generator may not reflect the current Brazilian numbering plan (mobile numbers require 9 digits in DDD areas):

```js
// lib/locales/pt_BR/br/phone.js

const DDD_LIST = [
  '11','12','13','14','15','16','17','18','19', // SP
  '21','22','24',                               // RJ
  '27','28',                                    // ES
  '31','32','33','34','35','37','38',           // MG
  '41','42','43','44','45','46',                // PR
  '47','48','49',                               // SC
  '51','53','54','55',                          // RS
  '61',                                         // DF/GO
  '62','64',                                    // GO
  '63',                                         // TO
  '65','66',                                    // MT
  '67',                                         // MS
  '68',                                         // AC
  '69',                                         // RO
  '71','73','74','75','77',                     // BA
  '79',                                         // SE
  '81','87',                                    // PE
  '82',                                         // AL
  '83',                                         // PB
  '84',                                         // RN
  '85','88',                                    // CE
  '86','89',                                    // PI
  '91','93','94',                               // PA
  '92','97',                                    // AM
  '95',                                         // RR
  '96',                                         // AP
  '98','99',                                    // MA
];

function phone(opts = {}) {
  const type = opts.format || faker.helpers.arrayElement(['mobile', 'landline']);
  const ddd = opts.ddd || faker.helpers.arrayElement(DDD_LIST);

  if (type === 'mobile') {
    // Mobile: 9XXXX-XXXX (9 digits, must start with 9)
    const number = '9' + faker.string.numeric(4) + faker.string.numeric(4);
    return opts.raw ? `${ddd}${number}` : `(${ddd}) ${number.slice(0,5)}-${number.slice(5)}`;
  } else {
    // Landline: XXXX-XXXX (8 digits, starts with 2-5)
    const first = faker.helpers.arrayElement(['2','3','4','5']);
    const number = first + faker.string.numeric(3) + faker.string.numeric(4);
    return opts.raw ? `${ddd}${number}` : `(${ddd}) ${number.slice(0,4)}-${number.slice(4)}`;
  }
}

module.exports = { phone, DDD_LIST };
```

#### 3.3.4 CNPJ Format Update

The Brazilian government announced a new CNPJ format (alphanumeric) to roll out in 2026. The generator should support both:

```js
// New alphanumeric CNPJ format (effective 2026)
// Format: XX.XXX.XXX/XXXX-DD where X can be alphanumeric

function cnpjAlphanumeric() {
  const chars = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
  const randomChar = () => chars[Math.floor(Math.random() * chars.length)];
  const part1 = Array.from({ length: 2 }, randomChar).join('');
  const part2 = Array.from({ length: 3 }, randomChar).join('');
  const part3 = Array.from({ length: 3 }, randomChar).join('');
  const part4 = Array.from({ length: 4 }, () => String(Math.floor(Math.random() * 10))).join('');
  // Compute check digits using the updated Modulo 11 algorithm for alphanumeric
  // (implementation details per Receita Federal's official specification)
  const checkDigits = computeAlphanumericCnpjDigits(part1+part2+part3+part4);
  return `${part1}.${part2}.${part3}/${part4}-${checkDigits}`;
}
```

#### 3.3.5 State Code Generator

```js
// lib/locales/pt_BR/br/state.js

const STATES = [
  { code: 'AC', name: 'Acre', region: 'Norte' },
  { code: 'AL', name: 'Alagoas', region: 'Nordeste' },
  { code: 'AP', name: 'Amapá', region: 'Norte' },
  { code: 'AM', name: 'Amazonas', region: 'Norte' },
  { code: 'BA', name: 'Bahia', region: 'Nordeste' },
  { code: 'CE', name: 'Ceará', region: 'Nordeste' },
  { code: 'DF', name: 'Distrito Federal', region: 'Centro-Oeste' },
  { code: 'ES', name: 'Espírito Santo', region: 'Sudeste' },
  { code: 'GO', name: 'Goiás', region: 'Centro-Oeste' },
  { code: 'MA', name: 'Maranhão', region: 'Nordeste' },
  { code: 'MT', name: 'Mato Grosso', region: 'Centro-Oeste' },
  { code: 'MS', name: 'Mato Grosso do Sul', region: 'Centro-Oeste' },
  { code: 'MG', name: 'Minas Gerais', region: 'Sudeste' },
  { code: 'PA', name: 'Pará', region: 'Norte' },
  { code: 'PB', name: 'Paraíba', region: 'Nordeste' },
  { code: 'PR', name: 'Paraná', region: 'Sul' },
  { code: 'PE', name: 'Pernambuco', region: 'Nordeste' },
  { code: 'PI', name: 'Piauí', region: 'Nordeste' },
  { code: 'RJ', name: 'Rio de Janeiro', region: 'Sudeste' },
  { code: 'RN', name: 'Rio Grande do Norte', region: 'Nordeste' },
  { code: 'RS', name: 'Rio Grande do Sul', region: 'Sul' },
  { code: 'RO', name: 'Rondônia', region: 'Norte' },
  { code: 'RR', name: 'Roraima', region: 'Norte' },
  { code: 'SC', name: 'Santa Catarina', region: 'Sul' },
  { code: 'SP', name: 'São Paulo', region: 'Sudeste' },
  { code: 'SE', name: 'Sergipe', region: 'Nordeste' },
  { code: 'TO', name: 'Tocantins', region: 'Norte' },
];

function state(opts = {}) {
  const s = STATES[Math.floor(Math.random() * STATES.length)];
  if (opts.full) return s;
  if (opts.name) return s.name;
  return s.code; // default: return abbreviation
}

function stateByRegion(region) {
  const filtered = STATES.filter(s => s.region === region);
  if (!filtered.length) throw new Error(`Unknown region: ${region}`);
  return filtered[Math.floor(Math.random() * filtered.length)];
}

module.exports = { state, stateByRegion, STATES };
```

---

## 4. Test Coverage Improvements

### 4.1 Current State

The upstream project uses Mocha + Chai for testing, located in `test/`. Based on the repository structure, test coverage appears minimal, focused only on CPF, CNPJ, and credit card validity.

### 4.2 Recommended Test Structure

```
test/
  br/
    cpf.test.js
    cnpj.test.js
    cnpj-alphanumeric.test.js   (new)
    cep.test.js                 (new)
    pix.test.js                 (new)
    phone.test.js               (new)
    state.test.js               (new)
    rg.test.js                  (stub — RG generator is marked TODO upstream)
  locale/
    pt_BR.test.js
    country-names.test.js       (regression for #24)
  types/
    typings.test.ts             (compile-time type test using tsd)
```

### 4.3 Example Test: CPF Validation

```js
// test/br/cpf.test.js
const { expect } = require('chai');
const faker = require('../..');

function validateCpf(cpf) {
  const clean = cpf.replace(/\D/g, '');
  if (clean.length !== 11) return false;
  if (/^(\d)\1+$/.test(clean)) return false; // all same digit

  let sum = 0;
  for (let i = 0; i < 9; i++) sum += parseInt(clean[i]) * (10 - i);
  let d1 = 11 - (sum % 11);
  if (d1 >= 10) d1 = 0;
  if (d1 !== parseInt(clean[9])) return false;

  sum = 0;
  for (let i = 0; i < 10; i++) sum += parseInt(clean[i]) * (11 - i);
  let d2 = 11 - (sum % 11);
  if (d2 >= 10) d2 = 0;
  return d2 === parseInt(clean[10]);
}

describe('faker.br.cpf', () => {
  it('generates a valid CPF (unformatted)', () => {
    for (let i = 0; i < 100; i++) {
      const cpf = faker.br.cpf();
      expect(validateCpf(cpf)).to.be.true;
    }
  });

  it('generates a formatted CPF when format:true', () => {
    const cpf = faker.br.cpf({ format: true });
    expect(cpf).to.match(/^\d{3}\.\d{3}\.\d{3}-\d{2}$/);
  });

  it('generates distinct values (no constant seed collision)', () => {
    const values = new Set(Array.from({ length: 50 }, () => faker.br.cpf()));
    expect(values.size).to.be.greaterThan(40);
  });
});
```

### 4.4 Example Test: PIX Key Validation

```js
// test/br/pix.test.js
const { expect } = require('chai');
const faker = require('../..');

describe('faker.br.pix', () => {
  it('generates a valid phone PIX key in E.164 format', () => {
    const key = faker.br.pix({ type: 'phone' });
    expect(key).to.match(/^\+55\d{10,11}$/);
  });

  it('generates a valid EVP (random) key as UUID', () => {
    const key = faker.br.pix({ type: 'random' });
    expect(key).to.match(/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i);
  });

  it('generates a valid email PIX key', () => {
    const key = faker.br.pix({ type: 'email' });
    expect(key).to.include('@');
  });
});
```

### 4.5 Add Coverage Tooling

Update `package.json` to enforce a minimum coverage threshold:

```json
"scripts": {
  "test": "mocha 'test/**/*.test.js'",
  "test:coverage": "nyc --check-coverage --lines 80 --functions 80 --branches 70 npm test",
  "test:types": "tsd"
},
"nyc": {
  "include": ["lib/**/*.js"],
  "reporter": ["text", "html", "lcov"]
}
```

---

## 5. Modernization Roadmap

### Priority Order

| Priority | Task | Effort | Value |
|----------|------|--------|-------|
| 1 | Fix `lodash` runtime bug (#12) | 30 min | High |
| 2 | Sync fork with upstream | 1-2 hrs | High |
| 3 | Resolve all Dependabot security PRs | 1 hr | Medium |
| 4 | Add TypeScript typings (#13, #25) | 1-2 days | High |
| 5 | Add PIX key generator | 2-4 hrs | High |
| 6 | Add CEP generator with state support | 2-4 hrs | Medium |
| 7 | Add updated phone number generator | 2 hrs | Medium |
| 8 | Add state code generator | 1-2 hrs | Low |
| 9 | Add CNPJ alphanumeric format (2026 standard) | 4-8 hrs | Medium |
| 10 | Migrate to `@faker-js/faker` v8+ | 1-2 days | Medium |
| 11 | Increase test coverage to 80%+ | 1-2 days | Medium |
| 12 | Fix country name "Holanda" (#24) | 15 min | Low |
| 13 | Add CI/CD (GitHub Actions replacing Travis CI) | 2-4 hrs | Medium |

### 5.1 Replace Travis CI with GitHub Actions

Travis CI's free tier ended for open-source projects. The `.travis.yml` config in the repo should be replaced:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [master, main]
  pull_request:
    branches: [master, main]

jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [18, 20, 22]

    steps:
      - uses: actions/checkout@v4
      - name: Use Node.js ${{ matrix.node-version }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ matrix.node-version }}
          cache: 'npm'
      - run: npm ci
      - run: npm test
      - run: npm run test:coverage
```

---

## 6. Notes on the Fork vs. Upstream Strategy

Since the fork (`EmersonBraun/faker-br`) diverged in early 2021 and the upstream (`tamnil/faker-br`) has continued development, there are two viable strategies:

**Option A — Maintain as a true fork (diverging improvements)**
Sync with upstream, then build the additional features (PIX, CEP, TypeScript) on top, publishing under a distinct package name (e.g., `@emersonbraun/faker-br` on npm). This is appropriate if the goal is to own and publish an improved version.

**Option B — Contribute upstream**
Fix the open issues by submitting PRs to `tamnil/faker-br`. This is appropriate if the goal is to contribute to the community without maintaining a separate package.

Given the upstream's 13 open issues (many unmerged security updates) and the 4-year gap, Option A with selective cherry-picks from upstream is the most pragmatic path if active development is the goal.

---

*Generated by automated fork analysis on 2026-02-28.*
