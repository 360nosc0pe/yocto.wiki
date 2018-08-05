1. Clone everything

```
mkdir 360noscope
cd 360noscope
git clone --recursive https://github.com/360nosc0pe/yocto.git
git clone --recursive https://github.com/360nosc0pe/fpga.git
git clone --recursive https://github.com/360nosc0pe/docker_vivado.git
```

2. Run docker container

```
docker_vivado/run.sh
```

3. Build FPGA bitstream

```
cd /project/fpga
./generate_bistreams.sh sds1104xe
```

4. Build yocto Linux

```
cd /project/yocto
MACHINE=sds1104xe DISTRO=scope source scripts/setup-environment build
bitbake scope-image-dev
```

5. Set up an NFS-root somewhere and add your root fs

6. Run dnsmasq (on your host - not in the container)

```
cd /path/to/360noscope/scripts
<edit dnsmasq.sh to fit your needs>
sudo ./run_dnsmasq.sh
```

7. Load code via JTAG (in the container)

```
<edit jtag_load.tcl to fit your needs>
xsdb -eval 'source /project/yocto/scripts/jtag_load.tcl
```
