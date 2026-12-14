# Drawing API v1.0 — Parametrik SVG v0.13

## Çalıştırma / erişim

Tek dosyalı standalone.html veya index.html kullanın. **AI / API → Drawing API paneli** altında erişimi açın. Varsayılan kapalıdır; yeni sayfa oturumunda izinler yeniden verilmelidir. Salt okuma, düzenleme ve ayrıca SVG dışa aktarma izni vardır. Bu izinler yalnızca `DrawingAPI` komut arayüzüne aittir; aynı sayfada çalışan güvenilir JavaScript için bir güvenlik sandbox'ı değildir. Eski `DrawingEditor` geliştirme/test kancası uyumluluk için korunmuştur ve izin kontrolünden geçmez. Güvenilmeyen JavaScript'i konsola yapıştırmayın. Bu sürüm herhangi bir port açmaz, API anahtarı istemez, LLM sağlayıcısına veri göndermez.

## Protokol

`window.DrawingAPI.request({action, args?, expectedRevision?, expectedSession?})` senkron JSON uyumlu bir yanıt döndürür. `status` ve `schema` izin kapalıyken de çalışır, proje içeriğini döndürmez. Her yazma isteği `status` yanıtındaki güncel `revision` ve `session` değerini gerektirir. İnsan tarafından yapılan commit/undo/redo işlemleri de revizyonu ilerletir. Oturum kimliği sayfa açılışına özeldir. Başka oturuma ait komutlar reddedilir.

```js
const state = DrawingAPI.request({action:'status'});
const result = DrawingAPI.request({
  action:'create_rectangle',
  expectedRevision:state.revision,
  expectedSession:state.session,
  args:{id:'panel', x:'10mm',y:'10mm',width:'120mm',height:'80mm'}
});
console.log(result);
```

API panelindeki JSON komut alanına da aynı nesne (geçerli JSON) yazılabilir. Yazma komutlarında `expectedRevision` ve `expectedSession` paneldeki `status` sonucundan alınmalıdır. Yanıt `{ok,revision,session,result}` veya `{ok:false,revision,session,error:{code,message,commandIndex?}}` biçimindedir. API hata döndürdüğünde otomatik olarak yeniden yazma yapılmamalıdır. `REVISION_CONFLICT`/`SESSION_CONFLICT`: yeni durum ve geometriyi okuyup yeniden planlayın. `BUSY`: insan çizimi tamamlayana veya iptal edene kadar değişiklik yapmayın. `commandIndex` sıfır tabanlıdır.

### Atomic batch / dry run

```js
const state = DrawingAPI.request({action:'status'});
const commands = [
  {action:'create_rectangle',args:{id:'housing',x:0,y:0,width:'100mm',height:'60mm'}},
  {action:'create_ellipse',args:{id:'hole',cx:'20mm',cy:'20mm',rx:'3mm',ry:'3mm'}},
  {action:'create_operation',args:{id:'holes',type:'linear',sources:['hole'],args:{dx:'20mm',dy:0,count:3}}},
  {action:'create_operation',args:{id:'cut',type:'difference',sources:['housing','hole','op-holes-0-0','op-holes-1-0'],args:{tolerance:0.1,hide:1}}}
];
const request={action:'batch',expectedRevision:state.revision,expectedSession:state.session,args:{commands,preview:true}};
const preview=DrawingAPI.request(request); // aday JSON, mevcut çizim değişmez
if(preview.ok) console.log(preview.result.document);
// İnsan/ajan onayı sonrasında; arada revizyon değişmişse istek reddedilir:
// DrawingAPI.request({...request,args:{commands,preview:false}});
```

1–100 komut, 2 milyon JSON karakteri üst sınırı. Aday belge kopyasında her adımın geometri, kısıt ve işlem zinciri doğrulanır. Bir adım geçersizse aday atılır; çizim ve işlem geçmişi değişmez. Başarılı batch tek undo adımıdır. Read komutları batch içinde önceki adımların aday sonucunu okuyabilir. Undo/redo ve export batch içine konulamaz. Dry run görsel bir overlay değil, aday belge JSON'udur. Yeni fiziksel kimlikler önizleme ve gerçek commit arasında farklı olabilir; komutları tasarlarken önceki revizyona ait kimlikleri kullanın veya oluşturma sonrası tekrar sorgulayın.

## Komut kataloğu

Makine tarafından okunabilir `drawing-api-schema.json` ve `DrawingAPI.schema()` alan adlarını, türleri, zorunlu alanları ve komut erişim sınıfını verir. `batch`, `status`, `schema` dışında 27 komut:

- Okuma: `get_document`, `list_objects`, `get_geometry`, `get_parameters`, `validate_document`, `measure_distance`; `export_svg` ek izin gerektirir.
- Oluşturma: `create_rectangle`, `create_ellipse`, `create_line`, `create_polygon`, `create_path`.
- Düzenleme: `move_object`, `rotate_object`, `scale_object`, `set_style`, `set_rectangle_size`, `delete_object`.
- Parametrik: `set_parameter`, `add_constraint`, `remove_constraint`, `create_operation`, `update_operation`, `create_component`, `create_instance`.
- Geçmiş: `undo`, `redo`.

Sayısal uzunluklar dünya koordinatında CSS px; ifade metinleri `mm`, `px`, `inch` veya proje değişkenlerini destekler. Açı derecedir, SVG Y ekseni aşağı yönlüdür. Şekil oluşturmadaki ifadeler o anki sayısal geometriye çevrilir; kalıcı bağ için kısıt/işlem ifadelerini kullanın. `get_geometry` fiziksel düğüm ve kenar kimliklerini, dünya koordinatlarını ve kenar uzunluklarını verir. `add_constraint` düz fiziksel kenar ve düğüm kimliklerini kabul eder. İlişkiler çözülürken ilk referans sabit tutulur; uygun dikdörtgenler path'e dönüşebilir. `validate_document` çözümü bir kopyada denetler; `unresolved` hedefler ve `missing` işlemler raporlanır, `valid:true` bu hedeflerin tamamının mevcut olduğu anlamına gelmez. Üretilen ve kilitli objeler doğrudan değiştirilmez. Kaynak silme, bağlı ilişkiler varsa varsayılan olarak reddedilir; `allowMissing:true` açıkça izin verir.

`create_operation` türleri: offset(distance), mirror(ax,ay,bx,by), linear(dx,dy,count), radial(cx,cy,angle,count), path(count,orient,angle; ayrıca route), union/difference/intersection/xor(tolerance,hide). Boolean çıkarma ilk kaynağı baz alır. `count` doğrusal/dairesel dizide kaynak dahil toplam adettir. `hide`: 0 veya 1. `tolerance` px. `create_instance`: x,y,angle,sx,sy; component ID, isteğe bağlı fill/stroke. Çıktı ID'leri yanıtta döner; bunları sonraki işlemlerde kaynak olarak kullanın.

## Sınırlar ve sonraki aşama

API şu anda tarayıcı sayfası içinde ve Node çekirdeğinde yerel çağrılır. Harici ChatGPT/Claude/Ollama bağlantısı, REST, WebSocket, MCP, token doğrulama ve ajan kimliği v0.14 gateway aşamasıdır. Günlük oturum içidir, son 100 komutu tutar (son 12 gösterilir); denetim log'u güvenlik sınırı değildir. API, eski UI'nın tüm araçlarını henüz kapsamaz (örn. grup düzenleme, font, gradient ve SVG import komutları). Geometri motorunun mevcut tolerans ve çözüm sınırları geçerlidir. Ana iş parçacığında çalışan büyük komutlar UI'yi kısa süreli bloke edebilir.

## Testler

`node tests/drawing-api.test.cjs` ve `python tests/drawing_api_smoke.py` (Playwright + Chromium). Eski testler `tests/*.test.cjs` ve `tests/*smoke.py`. `python build.py` tek HTML oluşturur. `drawing-api.js` DOM bağımsızdır, gateway ve otomatik test ajanı için ortak komut çekirdeğidir.
