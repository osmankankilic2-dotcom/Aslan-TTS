# Aslan TTS — Türkçe Ekran Okuyucu Ses Modeli (Piper / ONNX)

![Format](https://img.shields.io/badge/Format-ONNX-blue) ![Odak](https://img.shields.io/badge/Odak-Eri%C5%9Filebilirlik-orange) ![Dil](https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-red)

**Aslan TTS**, görme engelliler ve ekran okuyucu kullanıcıları (**TalkBack**, **Jieshuo**, **NVDA**) için düşük gecikmeli, hızlı ve anlaşılır Türkçe konuşma sentezi sunmak üzere eğitilmiş açık kaynaklı yapay zeka ses modelidir.

## Özellikler
- **Anlık Tepki:** Ekran okuyucu gezintilerinde takılma yapmadan akıcı okuma sağlar.
- **Tam Çevrimdışı:** İnternet gerektirmeden doğrudan cihaz üzerinde çalışır.
- **Evrensel (`.onnx`):** Aynı dosyalar **Android (ARM)**, **Linux** ve **Windows** ile uyumludur.

## İndirme ve Kurulum
1. **[Releases (v1.0.0)](../../releases/tag/v1.0.0)** sayfasından `Aslan TTS.onnx` (61 MB) ve `Aslan TTS.onnx.json` (5.7 KB) dosyalarını aynı klasöre indirin.
2. **Android:** Sherpa-ONNX TTS veya Piper TTS motoruna modeli ekleyip **Ayarlar > Erişilebilirlik > Metin Okuma (TTS)** menüsünden seçin.
3. **Bilgisayar (Linux / Windows):** `pip install piper-tts` sonrası `piper --model "Aslan TTS.onnx" --output_file test.wav` komutuyla çalıştırın.

---
*Open-source, low-latency Turkish male Piper/ONNX TTS voice model built for screen readers (TalkBack, Jieshuo, NVDA) and offline accessibility.*
