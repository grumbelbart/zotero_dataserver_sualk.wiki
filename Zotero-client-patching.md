This script patches a zotero client add-on for firefox. Set MY_SYNC_URL and MY_API_URL to correspond to your local installation.

    #!/bin/bash

    # Config: URLs of your installation
    MY_SYNC_URL=sync.example.com
    MY_API_URL=example.com

    if [ $# -eq 0 ]
    then
          echo "USAGE:  patch.sh <name-of-xpi-file>"
          exit 1
    fi

    date > patchlog.txt

    echo "Removing old files"
          rm -rf patched >> patchlog.txt

    echo "Unpacking package"
          mkdir patched >> patchlog.txt 2>&1
          unzip $1 -d patched >> patchlog.txt 2>&1
          cd patched

    echo "Patching files"
          pushd chrome/content/zotero/xpcom > /dev/null
          awk '/SYNC_URL/{gsub(/sync.zotero.org/, "'"${MY_SYNC_URL}"'")};{print}' zotero.js > zotero1.js
          awk '/API_URL/{gsub(/api.zotero.org/, "'"${MY_API_URL}"'")};{print}' zotero1.js > zotero.js
          rm zotero1.js
          popd > /dev/null
          # since 4.0.26, configuration is in a different file
          pushd resource > /dev/null
          awk '/SYNC_URL/{gsub(/sync.zotero.org/, "'"${MY_SYNC_URL}"'")};{print}' config.js > config1.js
          awk '/API_URL/{gsub(/api.zotero.org/, "'"${MY_API_URL}"'")};{print}' config1.js > config.js
          rm config1.js
          popd > /dev/null

    echo "Re-assembling package"
          zip -rq ../$1.patched.xpi *
          cd ..

    echo "Done."
