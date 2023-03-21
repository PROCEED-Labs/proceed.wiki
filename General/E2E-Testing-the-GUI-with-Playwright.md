We use Playwright for end-to-end testing during development and prior to deployment via our CI system.

Playwright uses similar semantics as Jest for unit tests, except the tests are executed in a headlesss browser environment. They usually consist of actions a typical user might take (like creating or deleting processes) and then use assertions on certain DOM nodes to check if the website functions as expected.

You can find the documentation for Playwright [here](https://playwright.dev/docs/writing-tests) and also some common [best practices](https://playwright.dev/docs/best-practices).

# Example

The following code snippet shows how a Playwright test might look like.

It encapsulates a test case with `test('what is expected', async () => { /* test code */ })`.
The `page` prop is used to navigate, use locators to find DOM nodes and execute user actions.
By wrapping a locator in `expect()` you can assert that certain conditions are true and thus that the test should succeed.

```ts
import { test, expect } from '@playwright/test';

test('allows to add a new process', async ({ page }) => {
  // Add a new process.
  await page.goto('https://localhost:33083/#/process');
  await page.getByRole('button', { name: 'Add' }).click();
  await page.getByLabel('Name*').fill('My Process');
  await page.getByLabel('Description').fill('Very important process!');
  await page.getByLabel('Department', { exact: true }).click();
  await page.getByRole('option', { name: 'Marketing' }).locator('i').click();
  await page.getByRole('option', { name: 'Purchasing' }).locator('i').click();
  await page.locator('div').filter({ hasText: 'Add Process' }).first().click();
  await page.getByRole('button', { name: 'Add Process' }).click();

  // Check the process editor was opened.
  await expect(page).toHaveURL(/#\/process\/bpmn\/.*/);
  await expect(page.getByText('My Process Latest Version')).toBeVisible();
  await expect(page.locator('rect').first()).toBeVisible();

  // Check the new process is listed.
  await page
    .getByRole('tablist')
    .filter({ hasText: 'My Process Clear tab bar' })
    .getByRole('button')
    .nth(1)
    .click();
  await expect(page.getByText('My Process')).toBeVisible();
  await expect(page.getByRole('cell', { name: 'Marketing Purchasing' })).toBeVisible();
});
```
# Folder structure

All our tests should be located in the top-level `tests` folder to encourage de-coupling from implementation details.

We create separate folders for each "page" in our application. That might be one menu item (e.g. "Tasklist") or a sufficiently complex part of the GUI to justify its own dedicated space for tests (e.g. the BPMN editor as part of the processes tab).

* tests
  * tasklist
    * tasklist.page.ts
    * tasklist.fixtures.ts
    * tasklist.spec.ts
  * processes
    * processes.page.ts
    * processes.fixtures.ts
    * processes.spec.ts

    ...

In general, the scaffolding for an e2e test consists of three files. The first is a file for commonly re-used actions and locators (`tasklist.page.ts` above). This might look like the following example:

```ts
import { Locator, Page } from '@playwright/test';

export class TasklistPage {
  readonly page: Page;
  readonly emptyTasklist: Locator;

  constructor(page: Page) {
    this.page = page;
    this.emptyTasklist = page.getByText('There are currently no tasks in your queue.');
  }

  async goto() {
    await this.page.goto('/#/tasklist');
  }

  async addTask() {
    const page = this.page;

    // Start instance.
    await page.getByRole('link', { name: 'Executions' }).click();
    await page
      .getByRole('row', { name: 'My Process' })
      .getByRole('button', { name: 'Show Instances' })
      .click();
    await page.locator('span:nth-child(4) > .v-btn').first().click();
    await page.getByRole('link', { name: 'Tasklist' }).click();
  }
}
```

The second file is used to setup fixtures for our tests. Fixtures are helpful to re-use setup and clean-up code in multiple test files. They can also be composed to build more complex helpers while keeping the test files clean and readable. You can learn more about fixtures in the [Playwright docs](https://playwright.dev/docs/test-fixtures).

```ts
import { test as base } from '@playwright/test';
import { TasklistPage } from './tasklist.page';

// Declare the types of your fixtures.
type MyFixtures = {
  tasklistPage: TasklistPage;
};

// Extend base test by providing "tasklistPage".
// This new "test" can be used in multiple test files, and each of them will get the fixtures.
export const test = base.extend<MyFixtures>({
  tasklistPage: async ({ page }, use) => {
    // Set up the fixture.
    const tasklistPage = new TasklistPage(page);
    await tasklistPage.createUsertaskProcess();
    await tasklistPage.goto();

    // Use the fixture value in the test.
    await use(tasklistPage);

    // Clean up the fixture.
    await tasklistPage.removeAll();
  },
});

export { expect } from '@playwright/test';
```

The fixture can then be used in the `tasklist.spec.ts` file like `page` in the [example](#example) above. Here the actual tests are defined which ensure our tested parts of the application function as expected.

# VS Code Extension

TBD:
- screenshot and explanation of creating an Playwright test with the VSCode extension
- short explanation of important concepts