## 运行

```
docker run -d -P -it \
    --mount type=bind,source=/home/liminghao/data/mi/iot,target=/home/work/workspace/mi/iot/ \
    iot/centos:6-php5 \
    bash
```
