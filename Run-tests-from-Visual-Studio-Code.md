Refer to this article for more information: http://www.markuseliasson.se/article/debugging-jest-code/

Visual Studio Code work-space launch.json file:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Tests",
      "type": "node",
      "request": "launch",
      "program": "${workspaceRoot}/node_modules/react-scripts-ts/bin/react-scripts-ts.js",
      "stopOnEntry": false,
      "args": [
        "test",
        "--coverage",
        "--runInBand",
        "--env=jsdom"
      ],
      "cwd": "${workspaceRoot}",
      "preLaunchTask": null,
      "runtimeExecutable": null,
      "runtimeArgs": [
        "--nolazy"
      ],
      "env": {
        "NODE_ENV": "test"
      },
      "sourceMaps": false
    }
  ]
}
```

Description of arguments:

```
"args": [
  "test",
  "--coverage", // Run in coverage mode so react-scripts-ts doesn't enable watch
  "--runInBand", // Run the tests in a single thread for debugging
  "--env=jsdom"
],
```