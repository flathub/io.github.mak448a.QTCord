# Build instructions

Download flatpak-pip-generator
```shell
curl -o flatpak-pip-generator https://raw.githubusercontent.com/flatpak/flatpak-builder-tools/master/pip/flatpak-pip-generator.py

uv venv
source venv/bin/activate
uv pip install -r flatpak-pip-generator-reqs.txt
```

Then run 
```shell
bash generate.sh
```

<s>
Do a `python3 flatpak-pip-generator --checker-data requests platformdirs, etc.` to generate a json file (keep this separate!).
</s>


`flatpak-builder build-dir io.github.mak448a.QTCord.yml`
`flatpak-builder --user --install --force-clean build-dir io.github.mak448a.QTCord.yml`

## Resources
https://docs.flatpak.org/en/latest/first-build.html
https://docs.flatpak.org/en/latest/sandbox-permissions.html
