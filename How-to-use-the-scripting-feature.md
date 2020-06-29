# ElementZero supports the scripting system.

(Please note this area of the wiki is still a WIP).

For more information and documentation for the vanilla scripting API, click [here](https://minecraft.gamepedia.com/Bedrock_Edition_beta_scripting_documentation).

In addition to behavior packs, scripts can also be added to a dedicated `scripts` directory. These scripts also support ESM, which means you can use `import` and `export` statements, Just remember to append `.js` to the end.

# Using scripts

In order to enable scripting, you need to turn on experimental features. This can be done in `custom.yaml`.


The entrypoint for dedicated scripts is `scripts/index.js`. You can also put them in a behaviour pack.