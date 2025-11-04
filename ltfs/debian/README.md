HPE debian support
==================

Using debian branch:

```bash
    sudo apt install pkg-config libfuse-dev uuid-dev icu-devtools libxml2-dev
    sudo cp -i icu-config /usr/bin
     ./configure
    make
    sudo make install
    sudo ldconfig
```

The `ltfs` command may fail with `/proc/scsi/...` not found as it attempts to map the default `/dev/nst0`.
Instead, use the `sgX` device name:

```bash
    ltfs /mnt/lto -o devname=/dev/sg6
```


Files installed:

```bash
    /etc/ld.so.conf.d/HPE-SOS.conf
    /usr/local/
        bin/
            ltfs
            ltfsck
            mkltfs
            unltfs
        etc/
            ltfs.conf
            ltfs.conf.local
        lib/
            libltfs.a
            libltfs.la
            libltfs.so -> libltfs.so.0.0.0
            libltfs.so.0 -> libltfs.so.0.0.0
            libltfs.so.0.0.0
            ltfs/
                libdriver-ltotape.so
                libiosched-fcfs.so
                libiosched-unified.so
                libkmi-flatfile.so
                libkmi-simple.so
```
