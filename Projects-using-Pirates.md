Arrrrrr! Here lie the projects that have switched to using Pirates for their require hooks. Now that they have someone doing it for them, they can be off plundering treasure, instead of hacking require.

### Projects that use Pirates

* babel-register v7
* [buble-register](https://github.com/vadimdemedes/buble-register)
* [jsy-node](https://github.com/jsy-lang/jsy-node)
* [Sucrase](https://github.com/alangpierce/sucrase)
* [JSSpec](https://github.com/jsspec/jsspec)
* [Nexus](https://github.com/graphql-nexus/nexus)
* [esbuild-register](https://github.com/egoist/esbuild-register)
* [@swc/register](https://github.com/swc-project/register)
* [@stagas/utr](https://github.com/stagas/utr)
* [@tapjs/processinfo](https://github.com/tapjs/processinfo)

### Projects with bad require hooks.
Most non-pirate require hooks will still work fine with pirates, or other require hooks in general. These hooks don't.

* Babel 6 (See Above, [babel/babel#3062](https://github.com/babel/babel/pull/3062))

