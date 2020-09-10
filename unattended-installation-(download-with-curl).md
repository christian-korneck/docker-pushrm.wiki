This is an example how to download and install the latest release of `docker-pushrm` as Docker CLI plugin on Linux in one line of shell code (amd64, for other os/arch'es change the var at the beginning):

```
export FILENAME=docker-pushrm_linux_amd64 && export DESTDIR=$HOME/.docker/cli-plugins && mkdir -p "$DESTDIR" && DOWNLOAD_URL=$(curl --silent --fail --show-error https://api.github.com/repos/christian-korneck/docker-pushrm/releases/latest | jq -r ".assets | map(select(.name == \"$FILENAME\"))[0].browser_download_url") && curl --silent --fail --show-error -L $DOWNLOAD_URL -o "$DESTDIR/docker-pushrm" && chmod +rx "$DESTDIR/docker-pushrm"
```

