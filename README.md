# 🔥Nginx-rtmp-restream-server🔥

## Docker + Nginx RTMP 💻

### How to use 🔰 

OBS  -->  NginX Restream Server -->  Youtube , Twitch , Facebook , TikTok, Kick and more

### Install Reqirement 

````
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable --now docker
````

### Create Dir

````
mkdir -p ~/nginx-rtmp
nano ~/nginx-rtmp/nginx.conf
````


### Add file 

````
worker_processes auto;
events { worker_connections 1024; }

rtmp {
    server {
        listen 1935;
        chunk_size 4096;

        application live {
            live on;

            # Your restream target
            # push rtmp://a.rtmp.youtube.com/live2/YOURKEY;
            # push rtmp://live.twitch.tv/app/YOURKEY;
        }
    }
}

http {
    server {
        listen 8080;

        location /stat {
            rtmp_stat all;
            rtmp_stat_stylesheet stat.xsl;
        }

        location /stat.xsl {
            root /usr/local/nginx/html/;
        }
    }
}
````

### Run Docker 

````
docker run -d --name nginx-rtmp \
  -p 1935:1935 \
  -p 8080:8080 \
  -v ~/nginx-rtmp/nginx.conf:/etc/nginx/nginx.conf \
  tiangolo/nginx-rtmp
````

###  check status 

````
docker ps
````

### restart service
````
docker restart nginx-rtmp
````

#### like this work !!!
````
Up ... 0.0.0.0:1935->1935/tcp, 0.0.0.0:8080->8080/tcp nginx-rtmp
````

### Stream by OBS 

````
rtmp://YOUR-IP/live
key: test
````


# For Kick Platform (RTMPS)

````
mkdir -p /root/nginx-rtmp/stunnel
````

## สร้างไฟล์ 

1.
````
cat > /root/nginx-rtmp/stunnel/Dockerfile <<'EOF'
FROM alpine:3.20

# ติดตั้ง stunnel (เวอร์ชันใหม่ รองรับ TLS 1.3) + CA เผื่อเปิด verify ทีหลัง
RUN apk add --no-cache stunnel ca-certificates

COPY stunnel.conf /etc/stunnel/stunnel.conf

# รันแบบ foreground ให้ Docker จัดการ process และ log ได้
CMD ["stunnel", "/etc/stunnel/stunnel.conf"]
EOF
````

2.

````
cat > /root/nginx-rtmp/stunnel/stunnel.conf <<'EOF'
; รันแบบ foreground — log ออก docker logs
foreground = yes
debug = 5

; ลด latency TCP ทั้งขาเข้า/ออก
socket = l:TCP_NODELAY=1
socket = r:TCP_NODELAY=1

[kick-rtmps]
client = yes
; bind เฉพาะ loopback — ไม่เปิดออก LAN/ภายนอก
accept = 127.0.0.1:19350
; ⚠️ เทียบกับ Stream URL ใน Kick dashboard ถ้า hostname ต่าง ให้แก้บรรทัดนี้
connect = fa723fc1b171.global-contribute.live-video.net:443
; config มาตรฐานที่ใช้กันจริงกับ ingest นี้
verifyChain = no
EOF
````

## Build image

````
docker build -t kick-stunnel /root/nginx-rtmp/stunnel
docker images kick-stunnel
````
## run service 
````
docker run -d --name kick-stunnel --restart unless-stopped --network container:nginx-rtmp kick-stunnel
````

add Kick Stream to nginx.conf 

````
push rtmp://127.0.0.1:19350/app/<KICK_STREAM_KEY>;
````

## check status
````
docker exec nginx-rtmp nginx -t
````

# Restart before use 
````
docker restart nginx-rtmp && docker restart kick-stunnel
````








