# etcd

## Installing etcd's Benchmark Tool

You will need to use etcd's Go-based benchmark tool in the task. For this, please install Go on `node05` and execute all remaining commands on `node05`.

```bash
GO_VER=go1.27.5
wget -q --progress=bar:force --show-progress https://go.dev/dl/${GO_VER}.linux-arm64.tar.gz
```

`GO_VER` is only set in your current bash session. If you reconnect before finishing the installation, set it again.

Extract the archive into `/usr/local`, creating a Go file tree in `/usr/local/go`. Installation details: <https://go.dev/doc/install>.

```bash
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf ${GO_VER}.linux-arm64.tar.gz
```

This first removes any previous Go installation. Extracting a new Go version into an existing `/usr/local/go` mixes the files of both versions and is known to break the installation.

After extracting the files, the archive is no longer needed. Remove the archive.

```bash
rm ${GO_VER}.linux-arm64.tar.gz
```

Add the following line to the end of your `~/.environment_variables` file to add Go's binaries to `PATH` in every session.

```bash
export PATH="$PATH:/usr/local/go/bin"
```
E.g., via `sudo vi ~/.environment_variables` or `sudo nano ~/.environment_variables`.

Then apply the change to your current session via:
```bash
source ~/.environment_variables
```

Also, please download the benchmark tool, which is located in the `etcd` GitHub repository.

```bash
ETCD_VER=v3.7.4
wget -q --progress=bar:force --show-progress -O etcd-src.zip https://github.com/etcd-io/etcd/archive/refs/tags/${ETCD_VER}.zip
```

`ETCD_VER` is only set in your current bash session. If you reconnect before finishing the installation, set it again.

Now, unzip the archive into the directory `etcd-src`.

```bash
unzip etcd-src.zip -d etcd-src
```

The archive contains a single top-level directory (e.g., `etcd-3.7.4`, see via `ls etcd-src`). Move it to the `/opt` folder and remove the now empty `etcd-src` directory.

```bash
sudo mv etcd-src/* /opt/etcd-src &&
rmdir etcd-src
```

After extracting the files, the archive is no longer needed. Remove the archive.

```bash
rm etcd-src.zip
```

Navigate into the `etcd-src` directory.

```bash
cd /opt/etcd-src
```

Now, you can use etcd's benchmark tool with the following command.

```bash
go run ./tools/benchmark
```

When running this command for the first time, Go downloads all modules the benchmark tool depends on (many `go: downloading ...` lines) and compiles the tool. This may take a few minutes. Subsequent runs are much faster because the modules and build results are cached.

Since you do not provide any parameter with the above command, the tool should print the `--help` output.
