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
  stringTypes:
    - covertOperations.failureDescription
  typeLinks:
    globalVariables.baseConstructionUnlockResearch:
      - research
```

Name the file `linker.yml` and drop it in the mod 'root' folder, i.e. the same folder as `metadata.yml`.

## Important considerations / troubleshooting
*  When making any changes to it, make sure to reload vscode for the changes to take effect.
* if there's a syntax problem, it will not work at all. Try using a linter (like http://www.yamllint.com/) to see if your YAML is correct.