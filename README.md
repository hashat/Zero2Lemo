# Zero2Lemo
These are own notes to install [Lemonade](https://lemonade-server.ai/) (and every dependency) on Debian Trixie in early March, 2026

## License - or lack of
Standing on the shoulders of giants, there's very little I did myself other than mashing up instructions available here and there... I wish this will be to the benefit of everyone and perhaps someone takes it over to a more visible place in a more usable form. Do feel free to use this any way you want.

## The state of this tutorial
This is my own note taking. Bringing this to *production level* would take at least following my own instructions once more, from a clean machine state, but given the trubulent state of things, I'll just push it for everyone's benefit before even reading in detail.
If you find inaccuracies, do feel free to let me know by Issue, PR, whatever.
That said, when I see a better walkthrough than this, I'll just archive or delete it.

# Let's get started
I'm starting on Debian stable. (Actually, LMDE7, which is based on Debian stable.)

‼️ **Always do a backup before you install new kernel or new drivers!
Do a full system backup/snapshot before each install, and document your state, what was working at each stage.**

## First let's install a kernel
...from *testing*, >= 6.14

add to `/etc/apt/sources.list` or `/etc/apt/sources.list.d/official-package-repositories.list` depending on what you have.

> `deb http://ftp.at.debian.org/debian trixie-backports main contrib non-free non-free-firmware`

	$ sudo apt update
	$ apt search linux-image-amd64


At the time of writing this, the latest two were:

	linux-image-6.18.9+deb13-amd64                       - Linux 6.18.9 for 64-bit PCs (signed)
	linux-image-6.18.12+deb13-amd64                      - Linux 6.18.12 for 64-bit PCs (signed)

There was a bug until 6.18.7 documented at the bottom of [https://wiki.debian.org/XDNA](https://wiki.debian.org/XDNA), hopefully won't re-emerge (be merged) again.
As I'm writing this, I'm still using 6.18.9, but I have no reason to doubt 6.18.12 would also work.
Install the latest by

	$ sudo apt install -t trixie-backports linux-image-amd64

To see what's going on, it's good to have amdgpu_top from here: [https://github.com/Umio-Yasuno/amdgpu_top/releases](https://github.com/Umio-Yasuno/amdgpu_top/releases)
Download latest deb.

	$ sudo apt install amdgpu-top_0.11.2-1_amd64.deb # or whatever version you downloaded.

Run it by `amdgpu_top --gui` or `amdgpu_top --xdna` ...

## Install DKMS
... or make sure you have it properly configured. Read about it here: [https://wiki.debian.org/SecureBoot](https://wiki.debian.org/SecureBoot) Installing XRT, and especially AMDXDNA drivers will not work without it.

	$ sudo apt install dkms
	$ sudo dkms generate_mok
	$ sudo mokutil --import /var/lib/dkms/mok.pub # will prompt for one-time password: you 'set' it now, will provide it after reboot, only once.
	$ sudo mokutil --list-new # recheck your key will be prompted on next boot

Afterwards reboot your system and follow UEFI's onscreen instructions to confirm the key enrollment. If you are unsure how to proceed see these step-by-step instructions in Debian Wiki.

Once you boot back to the OS, you can verify in the logs that the key is loaded:

	$ sudo dmesg | grep cert


## Install XRT
As I'm writing this, `apt search xrt` gives libxrt1 from stable, nothing in backports. Need to build from source.

	$ sudo apt install build-essential devscripts lintian
	$ git clone https://salsa.debian.org/xilinx-packages-team/xrt.git
	$ cd xrt/
	$ sudo mk-build-deps --install debian/control
	$ debuild -b -uc -us
	$ cd ..
	$ sudo apt install ./xrt-xocl-dkms_*_amd64.deb ./libxrt*.deb
	$ sudo apt install ./libxrt*.deb
	$ sudo apt install ./python3-xrt_*_amd64.deb ./libxrt*.deb

Reboot if needed...
There's some verification steps

	xrt-smi examine #, and
	xrt-smi-validate #, but

1. these have never worked for me without sudo (not sure why), and

2. anyway, validate failed after step 1, lack of some model... Nevermind, by the end of the process we're gonna user other models anyway.


## Install AMDXDNA

Choose your weapons: maybe official repo is good, but I installed it from SuperMario's repo.

	$ git clone https://github.com/amd/xdna-driver
.. or ...

	$ git clone https://github.com/superm1/xdna-driver

... basically follow the `Readme.md` on GitHub, I've lost track of what I did, but roughly:

	$ cd xdna-driver
	$ git submodule update --init --recursive
	$ sudo ./tools/amdxdna_deps.sh  # will install a bunch of stuff, and in the end,
	   # it will say at the end we'll need to install HIP manually...
	   # I never did, maybe my AMD drivers were already good?
	   # Anyway, I don't recall I've ever installed ROCm or anything beyond usecase: Graphics...
	   # But maybe you'll need to. Follow the link which is the last, or previous to last line...
	$ cd xrt/build/
	$ ./build.sh -npu -opt
	$ sudo apt --reinstall --no-install-recommends install ./Release/*.deb
	$ cd ../../build
	$ ./build.sh -release
	   # If anything goes wrong, ./build.sh -clean and just redo with -release...
	   # Next step, install the driver. By here it is important you've DKMS properly set up,
	   # key already created and properly installed, otherwise module won't load.
	$ sudo apt --reinstall --no-install-recommends install ./Release/*.deb
	$ cd ..

If all good, now you you can start `amdgpu_top --gui` and observe under XDNA NPU Info section your FW version. Mario's script installed for me 255.something, but I'm not sure it was proper... Or at least I didn't find anywhere why it was different from the version in the kernel.org Git...
Therefore, I just downloaded from official source: [https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/amdnpu/17f0_10/npu.sbin.1.1.2.64](https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git/tree/amdnpu/17f0_10/npu.sbin.1.1.2.64)
Copied it into `/usr/lib/firmware/amdnpu/17f0_10/` (or whatever is applicable to your machine from the three directories, read up yourself. I guess Strix Point is 17f0_10, Kraken is 17f0_11, and Strix Halo is 1502_00... don't take my word on it, do your research. Also, download the right firmware.
... copied it into `/usr/lib/...` and linked `npu.dev.sbin` onto the new firmware `ln -s npu.sbin.1.1.2.64 npu.dev.sbin` obviously, before that, just rename whatever file is there.

If you wanna reboot again, and observe `amdgpu_top --gui`... or whatever other tool you have. You can try `xrt-smi examine` (with or without `sudo`) as well...


## Install FastFlowLM

First, buch of dependencies:

	$ source /opt/xilinx/xrt/setup.sh
	$ sudo apt install rust cargo libavcodec-dev libwscale-dev libavformat-dev libfftw3-dev # I hope I didn't make a lot of errors copying these package names.
	   # Rust is a Must, I think Cargo likely as well,
	   # the rest can be just inferred based on the compilation errors, if missing ;)

	$ git clone --recursive https://github.com/FastFlowLM/FastFlowLM.git # ! make sure to install this particular commit (or later?): d85a1777 ... But by the time anyone reads this likely this comment won't be important any longer
	$ cd FastFlowLM
	$ cmake -S src --preset linux-default
	$ ninja -C src/build
	$ sudo ninja -C src/build install
	$ sudo nano /etc/security/limits.conf # ... add the following two lines (yes, they start with the asterisks, observe the syntax in the default file):
	   *    soft    memlock    unlimited
	   *    hard    memlock    unlimited
In case of any issues, refer to: [https://lemonade-server.ai/flm_npu_linux.html](https://lemonade-server.ai/flm_npu_linux.html)

	$ flm validate


## Now you should be ready to install Lemonade itself.

No need to compile this time :)

Download: [https://github.com/lemonade-sdk/lemonade/actions/runs/22780642338/artifacts/5804880521](https://github.com/lemonade-sdk/lemonade/actions/runs/22780642338/artifacts/5804880521) ... `lemonade-deb.zip`, 4MB
Extract, sha256sum ends 9b43d2 on `lemonade-server_10.0.0_amd64.deb`.

	$ sudo apt install lemonade-server_10.0.0_amd64.deb

Maybe you might need to set `LEMONADE_FLM_LINUX_BETA=1` in `/etc/lemonade/lemonade.conf` ... or maybe not even with this version 10.0.0

After it's been built, I guess it's also started as a server.

	$ systemctl status lemonade-server # or sudo systemctl start, stop, disable, enable...

Go to your browser: [http://localhost:8000](http://localhost:8000) (by default, not sure where it will bind if you have there running anything... Anyway, `lemonade.conf` is your friend, I guess.)

Go to Model Manager (top icon on left), open FastFlowLM NPU (or any other backend you wish)... Download a model...
Select the model in the chat window, and start chatting.
Observe resource usage in status bar (very bottom), or via `amdgpu_top`.
Add your linux user to the `render` group to be able to observe NPU usage in 'Resources' app or similar monitor, if you feel like it. To me it suffices that if I start a model through Llama.cpp backend (and give a long prompt, e.g. "explain in 1000 words about what an NPU is"), GPU jumps to high utilization. If I go through FastFlowLM, it's minor utilization in GPU and CPU, and yet, the LLM gives response. Sweet. Not so fast like GPU, but no extra fan sound :)

Happy experimenting!

# Big respect
...to all the guys over at [AMD](https://www.amd.com/en/developer.html) and [Lemonade-server.AI](https://lemonade-server.ai/) who have made this happen! We love you [guys](https://discord.gg/5xXzkMu8Zk)!
