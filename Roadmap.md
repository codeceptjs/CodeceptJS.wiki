# ✅ 3.6

* Healers
* Refactored AI

# 4.0

* Disable promise chain globally or per test
* Migrate to ESM

Explicitly import helpers:

```js
// codecept.conf.js
import { Playwright } from 'codeceptjs/helpers'
import ExpectHelper from '@codeceptjs/expect-helper'

config = {
  helpers: {
    Playwright: {
    },
    ExpectHelper: {
      // maybe config here
    }
  }

}
```

Explicitly use all global functions in tests:

```js
import { debug, pause } from 'codeceptjs/debug';
import { inject, share, actor } from 'codeceptjs/container';
import { locate, secret, tryTo, retryTo, hopeThat, step, session, within } from 'codeceptjs/fns';
import { eachElement as $, expectElement, expectElements } from 'codeceptjs/els';
import { Given, When, Then } from 'codeceptjs/bdd';


```

# 4.1

* State management (similar to fixtures in Playwright)