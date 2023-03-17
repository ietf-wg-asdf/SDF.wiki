The following snippet for [Visual Studio Code settings](https://code.visualstudio.com/docs/languages/json#_mapping-in-the-user-settings) enables validation and code completion for SDF files (with filename extension `.sdf.json`).

```
    "json.schemas": [
    {
        "fileMatch": [
            "*.sdf.json"
        ],
        "url": "https://raw.githubusercontent.com/ietf-wg-asdf/SDF/master/sdf-validation.jso.json"
    }
    ]
```

