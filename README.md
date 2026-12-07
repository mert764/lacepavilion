# Lace Pavilion VR

Lace Wall araştırmasındaki yürünebilir pavyon simülasyonu, Meta Quest 3 (WebXR) için.

## GitHub Pages ile yayınlama (HTTPS)
1. GitHub'da yeni bir repo oluştur (ör. `lace-pavilion-vr`).
2. Bu klasördeki dosyaları (`index.html`, `README.md`, `.nojekyll`) repo köküne yükle.
3. Settings → Pages → Source: `Deploy from a branch`, Branch: `main` / `(root)` → Save.
4. Bir dakika sonra `https://<kullanici>.github.io/lace-pavilion-vr/` adresi hazır olur.

## Quest 3'te kullanım
1. Quest Browser'da bu adresi aç.
2. **Quest 3 VR'a gir** düğmesine bas.
3. Sol çubuk: yürü · Sağ çubuk: 30° dön · Baş: bak.

## Masaüstü
Sayfada "Walk inside (FPS)": WASD yürü, Shift koş, fare ile bak, Esc çık.

## Notlar
- Varsayılan mod gece parıltısı, zemin siyah (gündüzde koyu gri).
- Render Canvas2D ile her göz için ayrı çizilir; akıcılık düşerse `VR.w` çözünürlüğü (kodda `Math.round(vp.width*.55)`) küçültülebilir.
- Yerelde test: `python -m http.server`, ardından `adb reverse tcp:8000 tcp:8000` ve Quest'te `localhost:8000`.
