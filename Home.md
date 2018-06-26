## 运行

```
docker run -d -P -it \
    --mount type=bind,source=/src/webapp,target=/opt/webapp \
    iot/centos:6-php5 \
    bash
```
