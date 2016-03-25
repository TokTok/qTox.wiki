If you are using openal with pulseaudio support, you can benefit a few useful feature of pulseaudio to improve you call experience.
Put all you tips here!

First, you can list already loaded modules : 
`$ pactl list short modules`

# Noise and echo cancellation : module-echo-cancel
see #1655

`$ pactl load-module module-echo-cancel aec_method=webrtc`
`26`

`$ pactl unload-module 26`

more informations : 
* https://github.com/otcshare/pulseaudio/blob/master/src/modules/echo-cancel/module-echo-cancel.c
* https://wiki.archlinux.org/index.php/PulseAudio/Troubleshooting#Enable_Echo.2FNoise-Cancelation
* https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/Modules/#index45h3

# PulseAudio ducking 
see #257
NOT FINISH

`pactl load-module module-role-ducking trigger_roles=phone ducking_roles=music,video volume=0`

`PULSE_PROP='media.role=phone' qtox`

