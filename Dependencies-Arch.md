```bash
sudo pacman -S git cmake gcc-multilib qt5-base qt5-tools libsndfile fftw libvorbis lame \
libsamplerate libogg wine stk fluidsynth fltk jack2 sdl alsa-lib portaudio \
perl-list-moreutils perl-exporter-tiny perl-xml-parser
```
If you want to enable Carla, you should install [`carla-git`](https://aur.archlinux.org/packages/carla-git/) from AUR.

&nbsp;&nbsp;&nbsp;&nbsp;...done installing?  Next, [clone the source code](Compiling#clone-source-code)
<br><!-- End Section--><br>


## Troubleshooting
If `pacman` complains it can't find wine, you should [Enable the `multilib` repository](https://wiki.archlinux.org/index.php/official_repositories#Enabling_multilib).

Please feel free to [add something](Dependencies-Arch/_edit)!