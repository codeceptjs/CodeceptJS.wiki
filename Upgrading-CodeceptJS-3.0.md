CodeceptJS 3.0 is a new version of CodeceptJS with some breaking changes included. 
You should update your project following this guide to ensure that everything works correctly. 

### 1️⃣ Syntax Change

CodeceptJS 3.0 introduced a new syntax for declaring tests, instead of:

```js
Scenario('title', (I, loginPage) => {})
```
we use a new way of passing arguments into a test, via destruction:

```js
Scenario('title', ({ I, loginPage }) => {})
```

This works similarly to `inject()` command. This change was done to unify accessing [dependency injection container](https://codecept.io/pageobjects/#dependency-injection), and to provide better TypeScript support. 

To upgrade your project, you don't need to change manually all your tests. **Use [codecept3-upgrade tool](https://www.npmjs.com/package/codecept3-upgrade) to perform the migration**. Use it carefully, as it updates your current code.

If you use BDD-style project with Gherkin, no changes needed for this step. 

