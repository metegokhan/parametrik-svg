# Parametrik SVG

**Hem ikon hem parça, hem basit hem tam.**  
*Icons and parts. Simple when you want it, parametric when you need it.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**v0.14.0** — Serbest vektörel tasarım ve parametrik 2B Sketch/CAD yaklaşımını birleştiren, tarayıcıda çalışan açık kaynak çizim uygulaması.

## Projenin hikâyesi / Credits

**Vizyon ve tasarım: Mete (metegokhan). Kodlama: ChatGPT (OpenAI).**  
*Imagined and designed by Mete; vibe coded with ChatGPT.*

Bir insanın hayal ettiği, bir yapay zekânın kodladığı ve birlikte şekillendirdikleri bir tasarım aracı. Parametrik Kroki projesindeki hizalama altyapısından yola çıkılarak geliştirildi.

## Kullanım

- [GitHub Pages](https://metegokhan.github.io/parametrik-svg/) etkinleştirildiğinde uygulamayı doğrudan tarayıcıda açabilirsiniz.
- Alternatif olarak `index.html` dosyasını indirip güncel bir tarayıcıda açın. Temel çizim araçları çevrimdışı çalışır.
- Projeyi JSON olarak kaydedin; SVG olarak dışa aktarın. Otomatik kayıt bağımsız proje dosyasının yerini tutmaz.

## Özellikler

- Dikdörtgen, elips, çizgi, poligon, Bézier ve serbest çizim; düğüm düzenleme, segment kesme, parametrik köşe yuvarlatma.
- px, mm, inch; dinamik ölçüler, referanslar, snap, kesişim ve orta nokta algılama.
- Kalıcı geometrik kısıtlar ve matematiksel parametreler.
- Gruplar, obje ağacı, hizalama, aynalama, offset, diziler, Boolean işlemleri ve bağlı bileşenler.
- Gradient, metinden path, konturdan path, SVG içe ve dışa aktarma.
- İşlem geçmişi, otomatik kurtarma ve yerel Drawing API.
- İsteğe bağlı deneysel Universal Agent Runtime v0.14.0 entegrasyonu.

## Kaynak kodu

`index.html` uygulamanın tüm HTML, CSS ve JavaScript kodunu içerir; doğrudan düzenlenebilir. Temel kullanım için derleme, sunucu veya kurulum gerekmez.

Ajan geliştiricileri için [Drawing API kılavuzu](svg-drawing-core/DRAWING_API.md) ve [JSON komut şeması](svg-drawing-core/drawing-api-schema.json) depoda bulunmaktadır.

## Sürüm ve sınırlar

Yayın adayı v0.14.0 (SVG v0.13 + ilk Agent Runtime entegrasyonu). Tüm SVG standartları ve geometrik uç durumlar desteklenmez. Eğri Boolean işlemleri yaklaşık hesaplanır. WebGPU/WebLLM ve Ollama adaptörleri deneysel olup model ağırlıkları dahil değildir; gerçek model çıkarımı bu sürümde doğrulanmamıştır. Agent Runtime bağımsız bir proje olarak geliştirilmektedir; bu ilk entegrasyon anlık görüntüsüdür.

## Lisans / License

Projenin kendi kaynak kodu MIT lisanslıdır. Gömülü üçüncü taraf bileşenlerin lisans bildirimleri `index.html` içinde korunmuştur. İsteğe bağlı harici modeller ve kütüphaneler kendi lisans koşullarına tabidir.
