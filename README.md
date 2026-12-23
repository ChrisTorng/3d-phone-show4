# 3D 手機展示平台

使用 Three.js 展示 3D 手機模型及規格，左側選擇型號、右側顯示資訊；支援旋轉、縮放與自動展示。

```sh
pip install -r requirements.txt
python index.py
```

開啟 http://localhost:5000/。Flask 提供本機服務，Vercel 設定位於 `vercel.json`。新增模型時，將 GLB/GLTF 放入 `models/`，在 `data/phones.json` 增加對應項目。

程式採 [MIT License](LICENSE)，第三方模型依原始授權。
