WRT3200ACM running LEDE trunk (hash: c58bce68ead02b62f8a825e664b6b3bcefb9a7b3)

SoX: 14.4.2  
libFLAC: 1.3.2  
ffmpeg: 3.2.6 / 3.3.2 (arm, neon, vfp, fpu enabled, no size optimization)  
LAME: 3.99.5  
mpg123: 1.25.2 (arm + neon optimization)  
madplay: 0.15.2b (libmad 0.15.1b)

### **Decoding FLAC to wav**

SoX (via libFLAC):
```
Command being timed: "sox sample.flac sample-dec-sox.wav"
User time (seconds): 1.77
System time (seconds): 0.04
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 1.81s
Maximum resident set size (kbytes): 8304
```

ffmpeg 3.2.6:
```
Command being timed: "ffmpeg -i sample.flac -acodec pcm_s16le sample-dec-ffmpeg.wav"
User time (seconds): 1.48
System time (seconds): 0.08
Percent of CPU this job got: 172%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 0.90s
Maximum resident set size (kbytes): 18064
```

ffmpeg 3.3.2:
```
Command being timed: "ffmpeg -i sample.flac -acodec pcm_s16le sample-dec-ffmpeg.wav"
User time (seconds): 1.37
System time (seconds): 0.20
Percent of CPU this job got: 171%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 0.91s
Maximum resident set size (kbytes): 17808
```

### **Encoding from wav to MP3**

LAME:
```
Command being timed: "lame -V 0 sample-dec-sox.wav sample-enc-lame.mp3"
User time (seconds): 29.26
System time (seconds): 0.11
Percent of CPU this job got: 98%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 29.68s
Maximum resident set size (kbytes): 8560
```

SoX (via liblame):
```
Command being timed: "sox sample-dec-sox.wav -C 0.0 sample-enc-sox.mp3"
User time (seconds): 26.36
System time (seconds): 0.07
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 26.44s
Maximum resident set size (kbytes): 9152
```

ffmpeg 3.2.6 (via liblame):
```
Command being timed: "ffmpeg -i sample-dec-sox.wav -codec:a libmp3lame -qscale:a 0 sample-enc-ffmpeg.mp3"
User time (seconds): 27.11
System time (seconds): 0.10
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 27.22s
```
ffmpeg 3.3.2 (via liblame):
```
Command being timed: "ffmpeg -i sample-dec-sox.wav -codec:a libmp3lame -qscale:a 0 sample-enc-ffmpeg.mp3"
User time (seconds): 27.08
System time (seconds): 0.12
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 27.21s
Maximum resident set size (kbytes): 22112
```

### **Decoding MP3 to wav**

LAME (builtin):
```
Command being timed: "lame --decode sample-enc-lame.mp3 sample-enc-lame-dec-lame.wav"
User time (seconds): 3.70
System time (seconds): 0.20
Percent of CPU this job got: 98%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 3.94s
Maximum resident set size (kbytes): 8304
```

mpg123:
```
Command being timed: "mpg123 -w sample-enc-lame-dec-mpg123.wav sample-enc-lame.mp3"
User time (seconds): 1.36
System time (seconds): 0.12
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 1.48s
Maximum resident set size (kbytes): 3600
```

ffmpeg 3.2.6:
```
Command being timed: "ffmpeg -i sample-enc-lame.mp3 -acodec pcm_s16le sample-enc-lame-dec-ffmpeg.wav"
User time (seconds): 2.77
System time (seconds): 0.07
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 2.84s
Maximum resident set size (kbytes): 17776
```

ffmpeg 3.3.2:
```
Command being timed: "ffmpeg -i sample-enc-lame.mp3 -acodec pcm_s16le sample-enc-lame-dec-ffmpeg.wav"
User time (seconds): 2.82
System time (seconds): 0.04
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 2.87s
Maximum resident set size (kbytes): 18464
```

madplay (via libmad):
```
Command being timed: "madplay --output=sample-enc-lame-dec-madplay.wav sample-enc-lame.mp3"
User time (seconds): 4.29
System time (seconds): 0.04
Percent of CPU this job got: 99%
Elapsed (wall clock) time (h:mm:ss or m:ss): 0m 4.34s
Maximum resident set size (kbytes): 30016
```