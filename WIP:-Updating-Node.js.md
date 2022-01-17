[Node.js](https://nodejs.org/en/) is a build-time dependency for Uyuni's frontend. Node.js should be kept up-to-date with a stable version that's in long-term support (LTS), please see [Node's lifecycle](https://nodejs.org/en/about/releases/).  

Here's the checklist to update Node.js:  

 - [ ] Update `engines.node` in [`susemanager-frontend/package.json`](https://github.com/uyuni-project/uyuni/blob/master/susemanager-frontend/package.json)
 - [ ] Update `node-version` in [all workflows in `.github/workflows` that require it](https://github.com/uyuni-project/uyuni/search?q=node-version)
 - [ ] Update Almalinux project config in [the project configuration in `systemsmanagement:Uyuni:Master`](https://build.opensuse.org/projects/systemsmanagement:Uyuni:Master/prjconf)
 - [ ] Check that `nodejs-default` (**TODO: Add a link to `nodejs-default`**) includes at least the version you want to update to (should be no-op since `nodejs-default` tracks the LTS lifecycle)