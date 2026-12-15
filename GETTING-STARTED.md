# Getting started

From an empty SD card to a running workload on your Raspberry Pi. Every example in
[`examples/`](./examples) is one compose file that you can run as it is, then change.

You need a Raspberry Pi 4 (a Pi 5 is not covered here), an SD card or SSD, a computer with
Docker and the `admrl` command-line tool, and internet on the Pi for first starts. Several
examples install packages when they start.

## 1. Build the image

In this folder, `admiral.yaml` says what to build. It points at the smallest example,
`hello-nginx`, so the first image boots something that proves the device works.

```sh
admrl build --check     # validates admiral.yaml and the compose file
admrl build             # writes admiral-rpi-<name>.img
```

The first build adds a `root:` line to `admiral.yaml`. Keep it. Run `admrl build boards` to
see the supported boards; this repo uses `rpi`.

## 2. Write it to the card and boot

Write the `.img` to the SD card with Raspberry Pi Imager (choose **Use custom**), or with
`dd`, which erases the target disk, so check the disk name twice. Put the card in the Pi,
connect HDMI if the example uses a screen, and power it on. The first boot takes a few
minutes.

## 3. Trust the device

The Pi and your computer need to be on the same network.

```sh
admrl local trust
```

It shows a fingerprint. Compare it with the fingerprint on the Pi's screen (press Tab for
details) before you accept. Then check the device:

```sh
admrl local status
```

`admrl local status` also tells you the device's name. The commands below call it `<device>`.

## 4. Switch workloads

A Pi runs one workload at a time. Applying another compose file replaces the whole workload.
Named volumes stay, so installed packages and files survive a switch.

There are three ways to switch. They do the same thing; pick whichever suits you. The first two
need no account and no internet.

### Way 1: change `compose:` in `admiral.yaml`

Edit the `compose:` line, then apply:

```yaml
compose: examples/pihole/docker-compose.yml
```

```sh
admrl local apply <device> --dry-run   # show what will change
admrl local apply <device>             # apply it
```

### Way 2: pass the file to the CLI

Leave `admiral.yaml` alone and name the compose file on the command line:

```sh
admrl local apply <device> --compose examples/pihole/docker-compose.yml --dry-run
admrl local apply <device> --compose examples/pihole/docker-compose.yml
```

Way 2 is handy for trying something without touching the file. Way 1 keeps a record of what
the device should run, and `admrl build` uses it as the workload a new image boots with.

### Way 3: use the Admiral dashboard

The dashboard manages the Pi from the web, from anywhere, with an account. It needs the Pi to
have internet, because the Pi registers with Admiral before you can claim it.

1. **Claim the Pi once.** The Pi's screen shows a pairing key. Sign in at
   [app.admrl.co](https://app.admrl.co), go to **Devices**, then **Add Host**, and enter the key.
   When it asks what the device should run, keep the default, **Keep what this device is
   running**, so nothing restarts. (From this folder, `admrl claim` does the same without a
   pairing key.)
2. **Add an example as a configuration.** Open **Configurations**, choose **New configuration**,
   pick **Import docker-compose.yml** as the source, paste the example's compose file and
   choose **Check compose file**, then save it.
3. **Assign it to the Pi's fleet.** Open the fleet the Pi is in and choose **Assign
   Configuration**. The Pi switches to the new workload. To go back, assign the old
   configuration again.

You can also edit the Pi's existing configuration to create a new version. The dashboard shows
the device's workload status, including a rollback and its reason, if a service fails after an
update.

Mixing routes on one Pi is easy to get confused by: each route replaces the whole workload, and
each only knows about what it sent last. Pick one route per Pi while you work.

## 5. Watch it run

```sh
admrl local status <device>                    # what is running, and any rollback reason
admrl local logs <device> -f                   # all services; add --service NAME for one
admrl shell <device> --service NAME            # a shell inside a service
admrl exec -i <device> --service NAME -- sh -c 'cat > /data/file' < local-file   # copy a file in
```

If a service fails shortly after an apply, the device returns to the previous version by
itself. `status` shows why. A service that must do slow work on first start (an install, a
download) should retry in a loop instead of exiting, or it will trigger that rollback.

## Things that catch people

* **"Nothing to change".** `local apply` compares against the last configuration it sent. If
  you fixed a file after a rollback and it says nothing changed, change anything in the file
  (an environment value is enough) and apply again.
* **Use host networking.** Every example sets `network_mode: "host"`. Bridge networking did
  not work on the image these examples were tested on.
* **`/tmp` is memory.** It counts against the Pi's RAM. Put downloads on a named volume.
* **The screen.** Examples that draw to HDMI use `x-admrl: tty: true`, which gives the service
  the screen and keyboard and returns the status console when it stops. This hand-off is the
  least tested part of the repo. If the console is blank after you switch away from a screen
  example, apply another workload or power-cycle the Pi, and tell us.
* **First starts are slow.** `yolo-camera` installs about 700 MB and takes around ten minutes.
* **Plain compose `tty: true` does not give a service the screen.** Use `x-admrl`.
