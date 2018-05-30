# v2.0.0

**Narrative:** Work over whole plugin and break it down to its core feature (extraction). The emit files part should be done by the bundler / task runner, not by this plugin. In the end other modifications in the pipeline (sourceMap, minimize,  other plugins etc.) should also affect the extracted CSS.

**Agenda:**
1. move the combine feature into an own plugin / repo
2. don't emit files within the plugin by default (at the most optional) but use the bundler (webpack) instead
3. simplify output option if `false` (boolean instead of object)
4. remove stats option in favor of [postcss/postcss-reporter](https://github.com/postcss/postcss-reporter)

# v1.0.0

**Narrative:** Make the plugin production ready and add some complete examples so it's easier to start using it.

**Agenda:**
1. JS unit tests
2. complete examples for common bundlers & task runner
3. CSS minify support