# Pi Bake Off examples

Starter workloads for the **Holiday Pi Bake Off**: a free, worldwide, skill-judged holiday
build challenge. Build something weird, useful or ridiculous on a Raspberry Pi running
Admiral OS, publish it, and you could win an NVIDIA Jetson Orin (Grand Prize) or one of three
Raspberry Pi 5 boards (runner-ups).

Each example here is a single compose file. Run one as it is, borrow a piece of it, or use it
as the base for your entry. Start with [GETTING-STARTED.md](./GETTING-STARTED.md): it covers
building the image, flashing it, and switching between workloads both by editing
`admiral.yaml` and by using the `admrl` command.

## Three ways to run an example

| | Needs an account | Needs internet on the Pi | Use it for |
| :--- | :--- | :--- | :--- |
| **`admiral.yaml`**: set `compose:` and run `admrl local apply <device>` | No | No (only for the examples that install packages) | Keeping a record of what the device runs |
| **`admrl` command**: `admrl local apply <device> --compose FILE` | No | No (same) | Quick tries |
| **Admiral dashboard** at [app.admrl.co](https://app.admrl.co): claim the Pi, import the compose file, assign it | Yes | Yes | Managing the Pi from anywhere, or several Pis |

The first two are covered step by step in [GETTING-STARTED.md](./GETTING-STARTED.md#4-switch-workloads).
The dashboard route is in [the same guide](./GETTING-STARTED.md#way-3-use-the-admiral-dashboard).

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

### hello-nginx
Serves nginx on port 80. Open `http://<pi-address>/`. Good for checking the build, flash and
trust steps before anything harder.

### hardware-report
Logs a report you can read with `admrl local logs <device> -f`. Use it to see which GPIO
chips, GPU devices and I2C buses your Pi exposes.

### gpio-loopback
Connect one jumper wire from GPIO17 (physical pin 11) to GPIO27 (pin 13). The log shows
`PASS` with the wire and `FAIL` without. It uses libgpiod 2.x, which the Admiral kernel needs.

### gpu
Two services. `gpu-render` renders a triangle with no display and reports PASS or FAIL every
minute. `gpu-display` shows a spinning triangle on HDMI for 20 seconds every five minutes.
The timings are the `SHOW` and `PAUSE` values near the top of the file.

### pihole
Runs Pi-hole on the Pi. The admin page is `http://<pi-address>/admin`. If you leave the
password unset, Pi-hole prints a random one in its log (`admrl local logs <device> --service
pihole`). Set `FTLCONF_webserver_api_password` to choose your own.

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

Copy an example folder, edit its `docker-compose.yml`, and apply it with either method in
[GETTING-STARTED.md](./GETTING-STARTED.md#4-switch-workloads). Run `admrl build --check`
first to catch mistakes in the compose file.

Things the Pi 4 limits, so plan around them: about 1.8 GB of memory, no GPU compute for
machine learning (run models on the CPU), a small display memory pool (draw at 800 pixels
wide or less), and no CSI camera (use USB).
