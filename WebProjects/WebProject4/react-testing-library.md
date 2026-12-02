# React Testing Library

## Introduction

React Testing Library (RTL) is a JavaScript library for testing React components the way a real person uses them. Instead of checking a component's internal state or implementation details, it renders the component into a simulated browser environment and lets you find elements by what a user would see, such as visible text, labels, and roles. You then click, type, and check what appears on the screen.

A web developer should care because tests give you confidence that changes to your code have not broken something that used to work. RTL tests focus on behavior, so they keep passing when you refactor a component's internals and only fail when the user experience actually breaks. The library also nudges you toward accessible markup, since the best way to find an element is often by its ARIA role or label.

## Before You Start

Before using React Testing Library, you should be comfortable with:

- **HTML and the DOM:** knowing how elements, attributes, and events work in the browser.
- **JavaScript fundamentals:** functions, arrow functions, destructuring, and `async`/`await`, since many tests wait for things to appear.
- **React basics:** building function components, using props, and using hooks like `useState` and `useEffect`.
- **A package manager and terminal:** running `npm install` and `npm test` from the command line.
- **A test runner:** a basic understanding of Jest or Vitest, including `describe`, `it`/`test`, and `expect`, because RTL does not run tests by itself.
- **Basic accessibility ideas:** knowing what ARIA roles and form labels are makes RTL's queries much easier to use.

## How It Works

React Testing Library is used alongside a test runner (such as Jest or Vitest) and works in a repeatable cycle: render, query, interact, assert.

### 1. Install the tools

Install RTL and its helper packages as development dependencies:

```bash
npm install --save-dev @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

- `@testing-library/react` provides `render` and `screen`.
- `@testing-library/dom` is a required peer dependency of the React package.
- `@testing-library/jest-dom` adds readable matchers like `toBeInTheDocument()`.
- `@testing-library/user-event` simulates realistic user actions like typing and clicking.

### 2. Write a test

Here is a small example that tests a counter button:

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import Counter from './Counter';

test('increments the count when the button is clicked', async () => {
  const user = userEvent.setup();
  render(<Counter />);

  // Query: find elements the way a user would
  const button = screen.getByRole('button', { name: /increment/i });
  expect(screen.getByText('Count: 0')).toBeInTheDocument();

  // Interact: click like a real user
  await user.click(button);

  // Assert: check what is now on screen
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});
```

### 3. The four steps explained

1. **Render:** `render()` mounts your component into a virtual DOM (usually jsdom) so it can be inspected.
2. **Query:** `screen` offers methods to find elements. They come in three families:
   - `getBy...` finds an element and throws an error if it is missing.
   - `queryBy...` returns `null` if missing, which is useful for checking that something is *not* there.
   - `findBy...` waits for an element to appear, which is useful for asynchronous updates.
3. **Interact:** `userEvent` simulates clicks, typing, and keyboard use.
4. **Assert:** use `expect` with jest-dom matchers to confirm the result.

### 4. Run the tests

Run `npm test` in the terminal. The test runner reports which tests passed or failed, and most setups can re-run tests automatically each time you save a file.

### Query priority

RTL recommends choosing queries in an order that reflects how users and assistive technology find things: `getByRole` first, then `getByLabelText`, `getByPlaceholderText`, and `getByText`, and `getByTestId` only as a last resort.

## Pros and Cons

### Pros

- **Tests mirror real usage.** Because tests find elements by role, label, and text, they reflect what users actually experience.
- **Resistant to refactoring.** Tests do not depend on a component's internal state or structure, so you can rewrite the internals without breaking the tests.
- **Encourages accessibility.** Querying by role and label rewards well-structured, accessible HTML.
- **Large community and ecosystem.** It is widely used, well documented, and works with Jest, Vitest, and other tools.
- **Readable tests.** The render, query, interact, assert pattern is easy for teammates to follow.

### Cons

- **Learning curve for queries.** Choosing between `getBy`, `queryBy`, and `findBy`, and knowing which role or label to use, takes practice.
- **Not a full browser.** Tests run in a simulated DOM, so they cannot catch problems with real layout, CSS, or browser-specific behavior.
- **Requires extra setup.** You need a test runner and several companion packages before writing your first test.
- **Slower than testing internals directly.** Rendering real components and simulating events can take longer than isolated unit tests.
- **Async testing can be confusing.** Beginners often hit "not wrapped in act" warnings or forget to `await` user actions and `findBy` queries.

## Resources and Tips

### Resources

1. [React Testing Library Docs](https://testing-library.com/docs/react-testing-library/intro/) is the official documentation, covering setup, the API, and example tests.
2. [Testing Library Query Guide](https://testing-library.com/docs/queries/about) explains every query type and recommends which one to pick for each situation.
3. [Jest Documentation](https://jestjs.io/docs/getting-started) teaches the test runner that most RTL projects use for running tests and making assertions.
4. [Common Mistakes with React Testing Library](https://kentcdodds.com/blog/common-mistakes-with-react-testing-library) is an article by the library's creator that shows how to avoid frequent beginner errors.
5. [Testing Playground](https://testing-playground.com/) is an interactive tool that helps you find the best query for any element on a page.

### Tips for a Classmate Who Wants to Try It

- Start with a tiny component, like a button or counter, before testing anything complicated.
- Use `screen.debug()` to print the current DOM in your terminal when you are unsure what is being rendered.
- Prefer `getByRole` over `getByTestId`, and only add `data-testid` attributes when nothing else works.
- Use `userEvent` instead of `fireEvent` because it behaves more like a real person.
- Remember to `await` user actions and `findBy` queries to avoid timing problems.
- Test what the user sees and does, not how the component is built inside.
- Write the test first, watch it fail, then fix the component so you know the test actually checks something.
