# Debugging .Net core

To debug a core .net application in VS code, install the c# plugin,
and make sure that the build produces portable .pdb files.

To do that aff the `debugType` property to the project.json file, in the `buildOptions` object.

```json
{
    "buildOptions": {
        "debugType": "portable"
    }
}
```

