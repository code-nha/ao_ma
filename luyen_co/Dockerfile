# Web UI tải video từ URL (YouTube / TikTok / Facebook / Instagram / .mp4 / .m3u8)
#
# Build:  docker build -t luyen-co-downloader .
# Run:    docker run --rm -p 8765:8765 -v "%cd%/downloads:/downloads" luyen-co-downloader
#         (hoặc: docker compose up -d)
#
# Image chỉ chứa download_ui.py + yt-dlp + ffmpeg, KHÔNG kèm model ONNX của tool
# lọc ảnh (xem .dockerignore). Base Alpine vì ffmpeg bên đó nhẹ hơn Debian ~250 MB.

FROM python:3.12-alpine

ENV PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1 \
    TZ=Asia/Saigon

# ffmpeg là bắt buộc: yt-dlp cần để merge video+audio, và script gọi trực tiếp
# ffmpeg cho đường dự phòng khi link là .m3u8/.mp4 trực tiếp.
RUN apk add --no-cache ffmpeg ca-certificates tzdata

WORKDIR /app

COPY requirements-ui.txt ./
RUN pip install -r requirements-ui.txt

COPY download_ui.py ./

RUN mkdir -p /downloads /cookies
VOLUME ["/downloads"]

EXPOSE 8765

# --host 0.0.0.0 là bắt buộc trong container: mặc định 127.0.0.1 chỉ nghe trong
# container nên từ ngoài không vào được.
CMD ["python", "download_ui.py", "--host", "0.0.0.0", "--port", "8765", \
     "--out", "/downloads", "--no-browser"]
