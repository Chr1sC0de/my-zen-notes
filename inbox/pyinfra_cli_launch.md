# Pyinfra CLI Launch.json

```json
{
    // debug the deploy directly against dev
    "name": "Debug pyinfra CLI",
    "type": "debugpy",
    "request": "launch",
    "program": "${workspaceFolder}/.venv/bin/pyinfra",
    "args": [
        "--limit",
        "local",
        "-v",
        "-y",
        "inventory.py",
        "${file}"
    ],
    "gevent": true,
    "console": "integratedTerminal",
    "justMyCode": false,
    "cwd": "${workspaceFolder}"
}
```
