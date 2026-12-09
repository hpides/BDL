# etcd

## Prerequisites

You have already done the cluster setup. Unless otherwise noted, all commands must be run on all nodes. If, for a specific command, you are curious about the purpose of a used command line option, feel free to `man <command>` for further details.

## Installing etcd

ssh into the node and run the following steps and their commands.

Download the archive containing the binaries.

```bash
ETCD_VER=v3.7.4
wget -q --progress=bar:force --show-progress https://github.com/etcd-io/etcd/releases/download/${ETCD_VER}/etcd-${ETCD_VER}-linux-arm64.tar.gz
```

`ETCD_VER` is only set in your current bash session. If you reconnect before finishing the installation, set it again.

Extract the archive's files.

```bash
tar -xzf etcd-${ETCD_VER}-linux-arm64.tar.gz --one-top-level --strip-components=1
```

Briefly view the extracted files. These should contain the executable binary files `etcd`, `etcdctl`, and `etcdutl`.

```bash
ls -al etcd-${ETCD_VER}-linux-arm64
```

Move the files to the `/opt` folder and create a data directory.

```bash
sudo mv etcd-${ETCD_VER}-linux-arm64 /opt/etcd
mkdir -m 700 /opt/etcd/tmp
```

`-m 700` gives only the owner access to the data directory, as etcd recommends.

After extracting the files, the archive is no longer needed. Remove the archive.

```bash
rm etcd-${ETCD_VER}-linux-arm64.tar.gz
```

Add the directory containing the binaries to `PATH`.
This allows calling the binaries without specifying their path.
Add the following line to the end of your `~/.environment_variables` file to use the updated `PATH` in every session.

```bash
export PATH="$PATH:/opt/etcd"
```
E.g., via `sudo vi ~/.environment_variables` or `sudo nano ~/.environment_variables`.

Then apply the change to your current session via:
```bash
source ~/.environment_variables
```

Now, you can call the three binaries mentioned above from any directory. Please verify that all binaries are executable by printing the binaries' versions.

```bash
etcd --version
etcdctl version
etcdutl version
```

## Documentation

If you have further questions or are curious about more etcd details, please visit <https://etcd.io/docs/v3.7/>.
For configuring etcd servers, you can find further details at https://etcd.io/docs/v3.7/op-guide/configuration/.
