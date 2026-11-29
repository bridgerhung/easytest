# EasyTest & MyET 分數計算服務

## 建置與安全更新

使用本專案 Dockerfile 建置；執行環境需要 Python 3.11.17 與 Expat 2.8.5 以上。
`requirements.txt` 維護主要依賴，`requirements.lock` 固定完整依賴與 SHA-256；
Docker 建置會驗證雜湊及依賴相容性。非 Docker 環境也必須更新底層 Expat，
只執行 `pip install` 無法更新 Python 內的 XML 函式庫。

```sh
docker compose -f docker-compose.yml build --pull
docker compose -f docker-compose.yml up -d
```

若從上一層目錄使用 `docker-compose.yaml`，請使用 `docker compose up -d --build`。
`docker-compose-production.yml` 使用發布映像；需先建置並發布新版映像，再 pull／重建容器。
更新主機上的檔案不會自動修補已運行的容器。

更新鎖檔時，在相同 Python 版本的隔離環境使用 pip-tools：

```sh
pip-compile --generate-hashes --strip-extras --output-file requirements.lock requirements.txt
```

建置後可在隔離容器跑安全回歸測試（測試資料使用程式產生）：

```sh
docker run --rm --network none --read-only --cap-drop ALL \
  --security-opt no-new-privileges --memory 512m --cpus 1 --pids-limit 256 \
  --tmpfs /tmp -e SECRET_KEY=test-only-key \
  -v "$PWD/tests:/tests:ro" YOUR_BUILT_IMAGE \
  python -m unittest discover -s /tests -p test_dependency_security.py
```

上傳 MyET 的 xlsx 檔案 或者 EasyTest 的 csv 檔，
本系統將為您計算成績並轉換為 Excel 檔案。。

使用方式


先建立環境變數（可由 `.env.example` 複製）：

- `SECRET_KEY`
- `TURNSTILE_SECRET_KEY`
- `TURNSTILE_SITE_KEY`
- `MAX_CONTENT_LENGTH`（預設 20971520，約 20MB）


```docker-compose.yml
version: "3.8"

services:
  flask-app:
    image: bridgerhung/easytest:latest
    restart: always
    ports:
      - "5000:5000" # 將容器內的 5000 映射到主機的 5000
    volumes:
      - ./uploads:/app/uploads # 映射上傳文件夾
      - ./results:/app/results # 映射結果文件夾
    # 可選：設置開發模式（移除可避免暴露問題）
```
