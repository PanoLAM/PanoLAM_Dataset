# PanoLAM Dataset

This repository provides download links for the data used by PanoLAM.

## Dataset Files

The dataset is hosted on OSS under:

```text
https://virutalbuy-public.oss-cn-hangzhou.aliyuncs.com/share/aigc3d/data/for_lipeng
```

It contains the following parts:

| Part | Files | Pattern |
| --- | ---: | --- |
| SphereHead | 50 | `rgba_camera_part2_rank{0..49}.tar.gz` |
| EG3D archives | 40 | `eg3d_0523/archive_{00..39}.tar` |

## Download

Create a data directory:

```bash
mkdir -p data/SphereHead data/eg3d_0523
```

Download SphereHead:

```bash
BASE_URL="https://virutalbuy-public.oss-cn-hangzhou.aliyuncs.com/share/aigc3d/data/for_lipeng"

for i in $(seq 0 49); do
  wget -c "${BASE_URL}/rgba_camera_part2_rank${i}.tar.gz" -P data/SphereHead
done
```

Download EG3D archives:

```bash
BASE_URL="https://virutalbuy-public.oss-cn-hangzhou.aliyuncs.com/share/aigc3d/data/for_lipeng"

for i in $(seq -w 0 39); do
  wget -c "${BASE_URL}/eg3d_0523/archive_${i}.tar" -P data/eg3d_0523
done
```

## Extract

Extract all downloaded archives:

```bash
for f in data/SphereHead/*.tar.gz; do
  tar -xzf "$f" -C data/SphereHead
done

for f in data/eg3d_0523/*.tar; do
  tar -xf "$f" -C data/eg3d_0523
done
```

