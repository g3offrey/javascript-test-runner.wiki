## Troubleshooting

### Debugging of TypeScript Jest test cases does not work

Most of the times this is caused by line numbers not correctly mapped by [ts-jest](https://github.com/kulshekhar/ts-jest/search?q=sourcemaps&type=Issues) in the generated souremap(s).

#### Possible solutions

1. Disable jest coverage generation by adding `"javascript-test-runner.additionalArgs": "--coverage=false"`   
to your Code workspace/folder settings ([Details](https://github.com/kulshekhar/ts-jest/issues/521)).
1. Downgrade ts-jest to  22.4.6 ([Details](https://github.com/kulshekhar/ts-jest/issues/601#issuecomment-405591405)).

#### Example configuration

package.json
```json
...
"jest": {
    "setupFiles": [
      "<rootDir>/test-shim.js",
      "<rootDir>/test-setup.js"
    ],
    "moduleFileExtensions": [
      "ts",
      "tsx",
      "js",
      "jsx",
      "json",
      "node"
    ],
    "transform": {
      "^.+\\.tsx?$": "ts-jest"
    },
    "testRegex": "(/__tests__/.*|(\\.|/)(test|spec))\\.(jsx?|tsx?)$",
    "testPathIgnorePatterns": [
      "/dist/",
      "/node_modules/"
    ],
    "collectCoverage": true
},
...
```

settings.json
```json
{
    "javascript-test-runner.additionalArgs": "--coverage=false"
}
```