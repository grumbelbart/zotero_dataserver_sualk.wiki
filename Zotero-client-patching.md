

`#!/bin/bash`


`if [ $# -eq 0 ]`
`then`
      `echo "USAGE:  patch.sh <name-of-xpi-file>"`
      `exit 1`
`fi`

`date > patchlog.txt`

`echo "Removing old files"`
      `rm -rf patched >> patchlog.txt`

`echo "Unpacking package"`
      `mkdir patched >> patchlog.txt 2>&1`
      `unzip  -d patched >> patchlog.txt 2>&1`
      `cd patched`

`echo "Patching files"`
      `pushd chrome/content/zotero/xpcom 2>&1 > /dev/null`
      `awk '/SYNC_URL/{gsub(/sync.zotero.org/, "sync.zotero.mvtec")};{print}' zotero.js > zotero1.js`
      `awk '/API_URL/{gsub(/api.zotero.org/, "zotero.mvtec")};{print}' zotero1.js > zotero.js`
      `rm zotero1.js`
      `popd 2>&1 > /dev/null`
      `# since 4.0.26, configuration is in a different file`
      `pushd resource 2>&1 > /dev/null`
      `awk '/SYNC_URL/{gsub(/sync.zotero.org/, "sync.zotero.mvtec")};{print}' config.js > config1.js`
      `awk '/API_URL/{gsub(/api.zotero.org/, "zotero.mvtec")};{print}' config1.js > config.js`
      `rm config1.js`
      `popd 2>&1 > /dev/null`

`echo "Re-assembling package"`
      `zip -rq ../.patched.xpi *`
      `cd ..`

`echo "Done."`
