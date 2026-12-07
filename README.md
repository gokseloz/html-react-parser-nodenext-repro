# html-react-parser NodeNext repro

Minimal reproduction for [remarkablemark/html-react-parser#2001](https://github.com/remarkablemark/html-react-parser/issues/2001).

With `moduleResolution: "NodeNext"`, calling the default export from an `.mts` file fails to type check.

```sh
npm install
npm run typecheck          # NodeNext: fails
npm run typecheck:bundler  # bundler: passes
```

Output of `npm run typecheck`:

```
src/index.mts(4,1): error TS2349: This expression is not callable.
  Type 'typeof import(".../node_modules/html-react-parser/lib/index")' has no call signatures.
```

- `src/index.mts` fails, `src/index.cts` passes (same code).
- Same result with TypeScript 5.9 and 7.0.
- The GitHub Actions run of this repo shows both jobs.

Versions: html-react-parser 6.1.10, typescript 7.0.2, @types/react 19.3.3.
