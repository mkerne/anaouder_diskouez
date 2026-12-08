---
marp: true
---

# A bep seurt

```sh
# pakañ ar video gant VLC
pactl list short sources
pulse://alsa_output.usb-Generic_USB_Audio_200901010001-00.HiFi__Line__sink.monitor
pulse://alsa_output.pci-0000_00_1f.3-platform-skl_hda_dsp_generic.HiFi__Speaker__sink.monitor
# enlakaat an istitloù er video
ffmpeg -i myvideo.mp4 -vf "subtitles=myvideo.srt:charenc=UTF-8:force_style='FontName=Sans,FontSize=22,Outline=1'" -crf 23 -c:a copy myvideo_copy.mp4
```

## Geriaoueg

- naouegezh artifisiel (IA)
- roudenn son (piste audio)
