---
layout: default
title: Infinix INBOOK X1 NEO
nav_order: 4
---

## Infinix INBOOK X1 NEO (Jasper Lake / `ESSX8326` / `SSP1`)

Tested and verified on:
- **Model / DMI**: `Infinix` / `Infinix INBOOK X1 NEO`
- **Board / BIOS**: `EM_JS325_200B_V2.0` (`JS325_V0.18.16`)
- **Audio Controller**: Intel Jasper Lake HD Audio `[8086:4dc8]`, Subsystem `Emdoor [2782:1b41]`
- **Codec / Link**: `ESSX8326:00` (`snd_soc_es8326`), `SSP1` (`sof-jsl-es8336-ssp1.tplg`, default `quirk mask 0x1`)
- **OS / Kernel**: Linux Mint 22.3 (Zena), kernel `7.0.0-56-generic`
- **GPIOs (`INT34C8:00`)**: `ACPI GPIO 0` = `gpio-6`, `ACPI GPIO 1` = `gpio-0`, `GpioInt(0)` = `gpio-171`

*(Note: wired 3.5mm headphones and Bluetooth audio work; internal/headset mic has not been tested on this model yet.)*

---

### 1. Preserve the `SSP1` bit in `quirk` (`0x91`, not `128`)

On the X1 NEO, `snd_soc_sof_es8336` auto-detects `quirk mask 0x1` (`SSP1`). Because the `quirk` module parameter **replaces** the auto-detected mask instead of OR-ing with it, setting `quirk=128` (`0x80`) drops `SSP1` down to `SSP0`.

Keep bit `0x1` set and claim both GPIOs:

```sh
echo "options snd_soc_sof_es8336 quirk=0x91" | sudo tee /etc/modprobe.d/es8336-quirk.conf
```

*(Here `0x91` = `145` = `SSP1 (0x01) | SPEAKERS_EN_GPIO1_QUIRK (0x10) | HEADPHONE_GPIO (0x80)` — mapping `speakers-enable` to `gpio-6` and `headphone-enable` to `gpio-0`.)*

---

### 2. Kernel `>= 6.18.9` DKMS patch (both GPIOs `out hi` + `0%`/pause fix)

On the X1 NEO, **both** `gpio-6` and `gpio-0` must be physically `out hi` (`ACTIVE LOW`, logical `0`) for the internal speakers to work. With stock kernel `>= 6.18.9` (commit `213c4e51267f`), only the boot startup sound plays before `pcm_pop_work_events()` flips `gpio-0` to `out lo` and silences the speakers.

Additionally, even after fixing `gpio_headphone` polarity, hitting `0%` volume, muting, or stopping playback can leave the speakers silent because `sof_8336_trigger()` forces `gpio_speakers` off on `STOP` without re-enabling it on `START` (also tracked in [thesofproject/linux#5967](https://github.com/thesofproject/linux/issues/5967)).

Both changes in `sound/soc/intel/boards/sof_es8336.c`:

```c
/* 1. In pcm_pop_work_events(): keep gpio_headphone same polarity as gpio_speakers */
	if (quirk & SOF_ES8336_HEADPHONE_GPIO)
		gpiod_set_value_cansleep(priv->gpio_headphone, priv->speaker_en);

/* 2. In sof_8336_trigger(): re-queue pcm_pop_work when playback starts/resumes */
	case SNDRV_PCM_TRIGGER_START:
	case SNDRV_PCM_TRIGGER_PAUSE_RELEASE:
	case SNDRV_PCM_TRIGGER_RESUME:
		if (priv->speaker_en == false && substream->stream == 0)
			mod_delayed_work(system_dfl_wq, &priv->pcm_pop_work,
					 msecs_to_jiffies(70));
		break;
```

*(Note: on Ubuntu/Linux Mint kernels with `linux-headers`, if `hda_dsp_common.h` fails on `#include "../../codecs/hdac_hda.h"`, remove that unused include line — `sof_es8336.c` only needs the `hda_dsp_hdmi_build_controls()` declaration. Make sure `Secure Boot` is disabled or sign the DKMS module before loading it.)*

---

### 3. `ES8326` mixer levels (for loudness & clean audio)

On `ESSX8326`, `alsa-ucm-conf` `1.2.10` fails to load the `HiFi` verb (it tries to set `DAC Mono Mix Switch`, which does not exist on ES8326) and falls back to `stereo-fallback`, leaving `SPKL`/`SPKR` low and `HPVol SPKVol` set to mono `HPL+HPL`.

Apply and persist clean stereo speaker levels:

```sh
amixer -c 0 sset 'HPVol SPKVol' 'HPVOL: HPL+HPR, SPKVOL: SPKL+SPKR'
amixer -c 0 sset 'DAC' 191
amixer -c 0 sset 'HPR' 191
amixer -c 0 sset 'SPKL' 191
amixer -c 0 sset 'SPKR' 191
amixer -c 0 sset 'PGA1.0 1 Master' 32
amixer -c 0 cset numid=26 3
amixer -c 0 cset numid=27 3
sudo alsactl store
```

*(Start your desktop volume around `55–70%` when testing. `numid=26` and `numid=27` are `HPL Volume` and `HPR Volume` — keeping them at `3` reduces analog distortion; bump back to `4` if you want more volume.)*

---

### 4. Verification & rollback

While playing audio, both GPIOs should read `out hi`:

```sh
sudo grep -E "speakers-enable|headphone-enable" /sys/kernel/debug/gpio
```

Expected:
```text
gpio-0   (                    |headphone-enable    ) out hi ACTIVE LOW
gpio-6   (                    |speakers-enable     ) out hi ACTIVE LOW
```

Test dropping volume to `0%` → back up, mute/unmute, pause/resume, and wired headphone plug/unplug.

To roll back the config:
```sh
sudo rm /etc/modprobe.d/es8336-quirk.conf
sudo dkms remove -m es8336-fix -v 1.1 --all   # adjust name/version if yours differs
```
