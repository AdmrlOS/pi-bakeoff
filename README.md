# Pi Bake Off examples

Starter workloads for the **[Holiday Pi Bake Off](https://admrl.co/holiday-pi-bake-off)**: a free,
worldwide, skill-judged holiday build challenge. Build something weird, useful or ridiculous on
a Raspberry Pi running Admiral OS, publish it, and you could win an NVIDIA Jetson Orin Nano Super
Developer Kit (Grand Prize) or one of three Raspberry Pi 5 boards (category prizes).

Each example here is a single compose file. Run one as it is, borrow a piece of it, or use it
as the base for your entry. Start with [GETTING-STARTED.md](./GETTING-STARTED.md): it takes a
blank SD card to a running example, from the Admiral dashboard or from the `admrl` command.

## The contest in short

| | |
| :--- | :--- |
| **Dates** | Opens 17 Dec 2026. Closes 11:59 pm AEDT, Sunday 17 January 2027 (12:59 pm UTC). Judging 18 to 25 Jan, winners 28 Jan, prizes ship by 5 Feb. |
| **Hardware** | Any device that runs Admiral counts. The Raspberry Pi is where most people start. |
| **Cost** | Free to enter. Admiral's Free plan covers up to five devices, no credit card. |
| **Grand Prize** | NVIDIA Jetson Orin Nano Super Developer Kit, for the highest overall score. |
| **Category prizes** | A Raspberry Pi 5 each for **Weirdest Build**, **Most Useful Robot or Device** and **Best Multi-Device Fleet**. One prize per entry. |
| **Judging** | Three judges, on skill: Originality & Weirdness (40), Technical Craft (35), Demo & Reproducibility (25). |

**To enter:**

1. Click **Use this template** on this repo (or start your own), and build your project.
2. Publish it as a public GitHub repo with your Dockerfile and a README that says how to
   reproduce it on Admiral. Tag the repo with the topic **`holiday-pi-bake-off`**; that is how
   we find you, and entries without it are not eligible.
3. Post a 60 to 120 second demo anywhere public.
4. Submit your links through the entry form on the
   [contest page](https://admrl.co/holiday-pi-bake-off#enter) before entries close. You can
   update your entry until the deadline.

Full rules, eligibility and prize terms are on the [contest page](https://admrl.co/holiday-pi-bake-off#rules).
Stuck? Ask in the [Discord](https://discord.gg/F5GECghpv), read the [docs](https://docs.admrl.co/),
or email help@admrl.co.

## Two ways to run an example

| | Needs an account | Needs internet on the Pi | Use it for |
| :--- | :--- | :--- | :--- |
| **Admiral dashboard** at [app.admrl.co](https://app.admrl.co): flash the installer, import the compose file, deploy it | Yes (free) | Yes | The main route: updates over the air, logs, rollback, and managing several Pis from anywhere |
| **`admrl` command, local mode**: build the image yourself, then `admrl local apply` | No | No (only for the examples that install packages) | Working offline, on your own network, with no account |

Both are covered step by step in [GETTING-STARTED.md](./GETTING-STARTED.md).

## Examples

| Folder | What it does | You need | Screen |
| :--- | :--- | :--- | :--- |
| [`hello-nginx`](./examples/hello-nginx) | A web server. The smallest working workload. | Nothing | No |
| [`hardware-report`](./examples/hardware-report) | Prints the board, GPIO chips, GPU nodes and I2C buses every minute. | Nothing | No |
| [`gpio-loopback`](./examples/gpio-loopback) | Drives GPIO17 and reads GPIO27 to prove the pins work. | One jumper wire | No |
| [`gpu`](./examples/gpu) | Renders a triangle on the GPU, offscreen and on HDMI. | HDMI monitor | Yes |
| [`pihole`](./examples/pihole) | A network-wide ad blocker. | Network | No |
| [`yolo-camera`](./examples/yolo-camera) | Object detection on a USB camera, with a live web page. | USB camera | No |
| [`retroarch`](./examples/retroarch) | A retro emulator with a menu and a 2048 game, driven from a USB keyboard. | HDMI, USB keyboard | Yes |

The log commands below use the CLI. From the dashboard, the device's page shows the same logs.

### hello-nginx
Serves nginx on port 80. Open `http://<pi-address>/`. Good for checking that the flash and
first boot worked before anything harder.

### hardware-report
Logs a report every minute. Use it to see which GPIO chips, GPU devices and I2C buses your Pi
exposes.

### gpio-loopback
Connect one jumper wire from GPIO17 (physical pin 11) to GPIO27 (pin 13). The log shows
`PASS` with the wire and `FAIL` without. It uses libgpiod 2.x, which the Admiral kernel needs.

### gpu
Two services. `gpu-render` renders a triangle with no display and reports PASS or FAIL every
minute. `gpu-display` shows a spinning triangle on HDMI for 20 seconds every five minutes.
The timings are the `SHOW` and `PAUSE` values near the top of the file.

### pihole
Runs Pi-hole on the Pi. The admin page is `http://<pi-address>/admin`. If you leave the
password unset, Pi-hole prints a random one in the `pihole` service's log. Set
`FTLCONF_webserver_api_password` to choose your own.

### yolo-camera
YOLOv8n on a USB camera, on the CPU, at about six frames per second. Open
`http://<pi-address>:8080` for the annotated video, or `/detections` for JSON. The first start
installs packages and exports the model, which takes around ten minutes.

### retroarch
RetroArch with a menu you drive from a USB keyboard: arrows move, **X** confirms, **Z** goes
back, **F1** opens the menu. Choose **Load Core**, then **2048**, then **Start Core**. To add
your own games, copy a ROM into the volume:

```sh
admrl exec -i <device> --service retro -- sh -c 'cat > /data/roms/mygame.nes' < mygame.nes
```

Use homebrew games or games you own.

## Making it your own

Copy an example folder, edit its `docker-compose.yml`, and deploy it the same way as the
examples: import it as a new configuration in the dashboard, or apply it with `admrl local
apply` (see [GETTING-STARTED.md](./GETTING-STARTED.md)). The dashboard checks the compose file
when you import it; on the CLI, run `admrl build --check` first.

Things the Pi 4 limits, so plan around them: about 1.8 GB of memory, no GPU compute for
machine learning (run models on the CPU), a small display memory pool (draw at 800 pixels
wide or less), and no CSI camera (use USB).
