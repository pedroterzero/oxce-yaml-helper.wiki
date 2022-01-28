# linker.yml

This allows adding type links, string types and builtin types to the extension without building/compiling a new version.

This is mostly created for [FtA](https://github.com/723Studio/X-Com-From-the-Ashes) because Finnik keeps creating so much new stuff ;)

Here is an example config file:

```yml
# linker.yml
config:
  builtinTypes:
    battleScripts.commands[].variable:
      - spawnUnit
  ignoreTypes:
    - foo.bar
  stringTypes:
    - covertOperations.failureDescription
  typeLinks:
    globalVariables.baseConstructionUnlockResearch:
      - research
```

Name the file `linker.yml` and drop it in the mod 'root' folder, i.e. the same folder as `metadata.yml`.

### builtinTypes

`builtinTypes` are types that are hardcoded in OXCE (c++ code) and cannot be read from vanilla `.rul` files. They can be added here so they don't trigger warnings.

More examples of builtinTypes: https://github.com/pedroterzero/oxce-yaml-helper/blob/main/src/definitions/builtinTypes.ts#L64

### ignoreTypes

`ignoreTypes` are types that simply should not be checked for whatever reason. Scripts are one example of this. I could probably wildcard these, but just to be on the safe side, I blacklist them manually

Examples of ignoreTypes: https://github.com/pedroterzero/oxce-yaml-helper/blob/main/src/definitions/ignoreTypes.ts#L1

### stringTypes

`stringTypes` are just simple translatable strings (and not references to other things). They need to be marked that way so they don't trigger warnings (and in the future they can be checked for missing translations)

Examples of stringTypes: https://github.com/pedroterzero/oxce-yaml-helper/blob/main/src/definitions/stringTypes.ts#L1

### typeLinks

`typeLinks` link references to a definition. In the example, `globalVariables.baseConstructionUnlockResearch` is linked to `research`. This means that the linker checks that the provided reference should be a `research` item. This means that the checker will check that a wrong reference (like an `item`, or a `soldier`) is not passed in by accident.
Also, this makes it so that the autocomplete provides the correct suggestions (it will only provide `research` suggestions for when typing in`baseConstructionUnlockResearch` and nothing else)

Examples of typeLinks: https://github.com/pedroterzero/oxce-yaml-helper/blob/main/src/definitions/typeLinks.ts#L8 

## Important considerations / troubleshooting
*  When making any changes to it, make sure to reload vscode for the changes to take effect.
* if there's a syntax problem, it will not work at all. Try using a linter (like http://www.yamllint.com/) to see if your YAML is correct.