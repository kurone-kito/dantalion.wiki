# 0. System requirements

- Node.js: v10.20 or later
  - OS independent: If Node.js works, it probably works in all environments.
- The app is written in ES2017. So, it should also work on some modern browsers.

# 1. Install

## CLI edition

```sh
npm install -g @kurone-kito/dantalion-cli
```

## Library edition

```sh
npm install --save @kurone-kito/dantalion-core
```

# 2. Get the personality

- API Reference: [[personality / getPersonality|API#personality-cli--getpersonality-library]]

## CLI edition

```sh
dantalion personality 1993-10-09
```

## Library edition

```ts
import { getPersonality } from '@kurone-kito/dantalion-core';
// const { getPersonality } = require('@kurone-kito/dantalion-core');

console.log(getPersonality('1993-10-09'));
```

## Result

- Type reference: [[Personality|Types#personality]]

```json
{
  "cycle": 10,
  "inner": "555",
  "lifeBase": "application",
  "outer": "789",
  "potential": ["Io", "Ii"],
  "workStyle": "125"
}
```

# 3. Get detailed information on personality

- API Reference: [[detail / getDetail |API#detail-cli--getdetail-library]]

## CLI edition

```sh
dantalion detail 555
```

## Library edition

```ts
import { getDetail } from '@kurone-kito/dantalion-core';
// const { getDetail } = require('@kurone-kito/dantalion-core');

console.log(getDetail('555'));
```

## Result

- Type reference: [[Detail|Types#detail]]

```json
{
  "affinity": {
    "biz": {
      "100": 0,
      "108": 3,
      "125": 2,
      "555": 3,
      "789": 1,
      "888": 2,
      "919": 1,
      "000": 0,
      "001": 2,
      "012": 2,
      "024": 0,
      "025": 0
    },
    "love": {
      "100": 0,
      "108": 0,
      "125": 3,
      "555": 2,
      "789": 2,
      "888": 2,
      "919": 0,
      "000": 2,
      "001": 2,
      "012": 3,
      "024": 0,
      "025": 2
    }
  },
  "brain": "left",
  "communication": "fix",
  "management": "hope",
  "motivation": "skillUp",
  "position": "quick",
  "response": "action",
  "vector": "economically"
}
```
