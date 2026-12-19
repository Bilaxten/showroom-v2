# Showroom v2 speed: BEFORE (showroomv2 cd1dcbe, as live)

Cache policy of the server: `vercel`; medians of 3 runs; all times in ms from navigation start. Chromium, GPU flags `--use-angle=d3d11 --enable-gpu --ignore-gpu-blocklist`, CDP throttling.

## desktop, no throttling

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 116 | 44 |
| poster fetched | 72 | 29 |
| JS fetched (entry chunk) | 52 | 14 |
| JS parsed, boot() starts | 111 | 32 |
| product.json in | 72 | 68 |
| GLB request starts | 179 | 424 |
| GLB fetched | 192 | 431 |
| GLB decode (meshopt, + webp textures for the pump) ms | 20 | 12 |
| env/HDR ready (HDR load + PMREM) | 265 | 128 |
| shader compile ms (programs) | 83 (6) | 38 (6) |
| viewer modules installed | 362 | 500 |
| first frame with the model | 526 | 641 |
| interactive (ready: intro usable) | 527 | 641 |
| long-task time over 50 ms (sum) | 153 | 98 |
| requests / transferred kB | 19 / 1053 | 18 / 5 |

**Product switch** (click on the other product's chip on the intro screen; 4000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 911 | 911 |
| turbofan to pump set, after idle | 1111 | 1111 |
| pump set back to turbofan | 899 | 899 |

runs (visible, live): no idle [[1057,1057],[724,724],[911,911]], after idle [[1008,1008],[1127,1127],[1111,1111]], back [[639,639],[899,899],[1132,1132]]

## desktop, Fast 3G (1.6 Mbit/s, 562 ms RTT)

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1600 | 1224 |
| poster fetched | 2276 | 1791 |
| JS fetched (entry chunk) | 2792 | 1191 |
| JS parsed, boot() starts | 2810 | 1214 |
| product.json in | 2489 | 2346 |
| GLB request starts | 2812 | 2679 |
| GLB fetched | 6940 | 3278 |
| GLB decode (meshopt, + webp textures for the pump) ms | 20 | 11 |
| env/HDR ready (HDR load + PMREM) | 4336 | 3553 |
| shader compile ms (programs) | 50 (6) | 292 (6) |
| viewer modules installed | 7056 | 3598 |
| first frame with the model | 7199 | 3696 |
| interactive (ready: intro usable) | 7201 | 3696 |
| long-task time over 50 ms (sum) | 129 | 52 |
| requests / transferred kB | 18 / 1031 | 17 / 5 |

**Product switch** (click on the other product's chip on the intro screen; 14000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 5296 | 5296 |
| turbofan to pump set, after idle | 5363 | 5363 |
| pump set back to turbofan | 3891 | 3891 |

runs (visible, live): no idle [[5296,5296],[5082,5082],[5853,5853]], after idle [[5119,5119],[5363,5363],[13741,13741]], back [[3741,3741],[3891,3891],[4448,4448]]

## phone 390x844 @3x, Slow 4G (1.6 Mbit/s, 150 ms RTT), 4x CPU

| step | cold (empty cache) | warm (second visit) |
|---|---:|---:|
| first paint (poster or name; FCP) | 1200 | 644 |
| poster fetched | 1247 | 671 |
| JS fetched (entry chunk) | 2430 | 438 |
| JS parsed, boot() starts | 2505 | 662 |
| product.json in | 1017 | 1130 |
| GLB request starts | 1598 | 1672 |
| GLB fetched | 5649 | 1872 |
| GLB decode (meshopt, + webp textures for the pump) ms | 56 | 142 |
| env/HDR ready (HDR load + PMREM) | 3681 | 1959 |
| shader compile ms (programs) | 219 (6) | 185 (6) |
| viewer modules installed | 6630 | 2697 |
| first frame with the model | 7530 | 3410 |
| interactive (ready: intro usable) | 7547 | 3410 |
| long-task time over 50 ms (sum) | 2615 | 1901 |
| requests / transferred kB | 19 / 1057 | 18 / 5 |

**Product switch** (click on the other product's chip on the intro screen; 10000 ms idle on the first page before the click; ms from click):

| switch | new product visible (poster; live model if no poster) | live model drawn |
|---|---:|---:|
| turbofan to pump set, no idle (worst case) | 6424 | 6424 |
| turbofan to pump set, after idle | 6046 | 6046 |
| pump set back to turbofan | 3654 | 3654 |

runs (visible, live): no idle [[6424,6424],[7393,7393],[6346,6346]], after idle [[7035,7035],[5720,5720],[6046,6046]], back [[3968,3968],[3654,3654],[3386,3386]]

