# Getting started

From an empty SD card to a running workload on your Raspberry Pi. Every example in
[`examples/`](./examples) is one compose file that you can run as it is, then change.

You need a Raspberry Pi 4 (a Pi 5 is not covered here), an SD card and reader, the official
power supply, and internet on the Pi. Several examples install packages when they start.

There are two routes. **Use the dashboard** (Part 1) unless you want to work offline with no
account; then use the `admrl` command in local mode (Part 2). Pick one route per Pi: each route
replaces the whole workload and only knows about what it sent last, so mixing them on one Pi
gets confusing.

# Part 1: the Admiral dashboard (recommended)

The dashboard sets the Pi up from your browser, updates it over the air, shows its logs, and
rolls a bad update back by itself. It is free on up to five devices.

## 1. Sign up

Create an account at [app.admrl.co/signup](https://app.admrl.co/signup). No credit card. The
dashboard opens its setup guide the first time you sign in.

## 2. Build the installer

In the setup guide, under **What do you have?**, choose **A board to flash**, then **Build an
installer**. Under **Board**, pick **Raspberry Pi**, and click **Build installer**. If you have
no fleet yet, **My first fleet** is created for you, and the image is set to join it on first
boot. The image builds in the background; download it from **Devices > Installers and
profiles** when it is ready.

The image contains your network settings and an enrolment key, so keep it to yourself.

## 3. Write it to the card and boot

Write the `.img` to the SD card with Raspberry Pi Imager (choose **Use custom**) or balenaEtcher.
`dd` works too, but it erases the target disk, so check the disk name twice. Put the card in
the Pi, connect a network cable (or set up Wi-Fi from the Pi's screen with **F3**), connect
HDMI if the example uses a screen, and power it on.

The first boot takes a few minutes. The Pi joins your fleet by itself, and the setup guide
moves on when the Pi appears under **Devices**.

## 4. Deploy an example

1. In the setup guide's last step (or later, under **Deploy > Configurations**), choose **New
   configuration** and pick **Import docker-compose.yml** as the source.
2. Paste an example's compose file, for example
   [`examples/hello-nginx/docker-compose.yml`](./examples/hello-nginx/docker-compose.yml), and
   choose **Check compose file**. Save it.
3. Click **Deploy** to assign it to your fleet. The Pi pulls the images and starts the workload.

## 5. Switch workloads

A Pi runs one workload at a time. To switch, import another example as a new configuration
and assign it to the fleet (open the fleet, then **Assign Configuration**). To go back, assign
the old configuration again. Named volumes stay, so installed packages and files survive a
switch.

You can also edit a configuration to create a new version; the fleet picks it up.

## 6. Watch it run

The device's page in the dashboard shows the workload status, each service's logs, and the
reason for a rollback if a service fails after an update.

For a shell inside a service, install the `admrl` command, sign in once, and connect. The Pi
opens no inbound ports, so there is no SSH server or VPN to set up:

```sh
admrl login                                    # once; approve the sign-in in your browser
admrl shell <device> --service NAME            # a shell inside a service
admrl exec -i <device> --service NAME -- sh -c 'cat > /data/file' < local-file   # copy a file in
```

`<device>` is the Pi's name in the dashboard.

# Part 2: the `admrl` command, local mode

Local mode needs no account and no internet: you build the image on your own computer and
manage the Pi over your local network. You need Docker and the `admrl` command-line tool.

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

As in Part 1, step 3: write the `.img` to the card, put it in the Pi and power it on. The first
boot takes a few minutes.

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

Applying another compose file replaces the whole workload. Named volumes stay. There are two
ways; they do the same thing.

**Change `compose:` in `admiral.yaml`**, then apply:

```yaml
compose: examples/pihole/docker-compose.yml
```

```sh
admrl local apply <device> --dry-run   # show what will change
admrl local apply <device>             # apply it
```

**Or pass the file on the command line**, leaving `admiral.yaml` alone:

```sh
admrl local apply <device> --compose examples/pihole/docker-compose.yml --dry-run
admrl local apply <device> --compose examples/pihole/docker-compose.yml
```

`--compose` is handy for trying something without touching the file. Editing `admiral.yaml`
keeps a record of what the device should run, and `admrl build` uses it as the workload a new
image boots with.

To move this Pi to the dashboard later, run `admrl claim` from this folder. It adds the Pi to
your organisation and keeps what it is running.

## 5. Watch it run

```sh
admrl local status <device>                    # what is running, and any rollback reason
admrl local logs <device> -f                   # all services; add --service NAME for one
admrl shell <device> --service NAME            # a shell inside a service
admrl exec -i <device> --service NAME -- sh -c 'cat > /data/file' < local-file   # copy a file in
```

# Things that catch people

* **Rollbacks.** If a service fails shortly after an update, the device returns to the previous
  version by itself, and the dashboard or `admrl local status` shows why. A service that must
  do slow work on first start (an install, a download) should retry in a loop instead of
  exiting, or it will trigger that rollback.
* **"Nothing to change".** `local apply` compares against the last configuration it sent. If
  you fixed a file after a rollback and it says nothing changed, change anything in the file
  (an environment value is enough) and apply again.
* **Use host networking.** Every example sets `network_mode: "host"`. Bridge networking did
  not work on the image these examples were tested on.
* **`/tmp` is memory.** It counts against the Pi's RAM. Put downloads on a named volume.
* **The screen.** Examples that draw to HDMI use `x-admrl: tty: true`, which gives the service
  the screen and keyboard and returns the status console when it stops. This hand-off is the
  least tested part of the repo. If the console is blank after you switch away from a screen
  example, deploy another workload or power-cycle the Pi, and tell us.
* **First starts are slow.** `yolo-camera` installs about 700 MB and takes around ten minutes.
* **Plain compose `tty: true` does not give a service the screen.** Use `x-admrl`.
