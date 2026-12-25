# Dalında

![Dalında, açık ve koyu görünüm](ekran/kapak.png)

Süresi yaklaşan hizmetleri ve gecikmiş faturaları tek listede toplayan WISECP modülü. Kimi aradığınızı ve ne konuştuğunuzu unutturmaz.

## Ne Yapar?

<table>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-1.png" width="100%" alt="Bugünün listesi">
            <h3>Bugünün Listesini Çıkarır</h3>
            <p>Aranması gerekenler, en acili en üstte sıralanır.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-2.png" width="100%" alt="Yaklaşan hizmetler">
            <h3>Riskteki Tutarı Söyler</h3>
            <p>Yenilenmezse ne kadar gelir kaybedeceğinizi gösterir.</p>
        </td>
    </tr>
    <tr>
        <td width="50%" valign="top">
            <img src="ekran/ekran-3.png" width="100%" alt="Görüşme kaydı">
            <h3>Görüşmeyi Hatırlar</h3>
            <p>Ne konuşuldu, müşteri hangi gün için söz verdi, yazılı kalır.</p>
        </td>
        <td width="50%" valign="top">
            <img src="ekran/ekran-4.png" width="100%" alt="Bu ayın sonuçları">
            <h3>Sonucu Gösterir</h3>
            <p>Bu ay kaç hizmet yenilendi, kaçı kaybedildi, görürsünüz.</p>
        </td>
    </tr>
</table>

Görüntülerdeki kişiler ve kayıtlar uydurmadır.

## Kurulum

1. Sağdaki **Releases** (sürümler) bölümünden `Dalinda-0.2.0.zip` dosyasını indirin.
2. WISECP’de **Araçlar → Eklentiler** sayfasını açın, **Yeni Eklenti Yükle** ile bu dosyayı seçin.
3. Modülü etkinleştirin. Sol menüde **Domatesli** başlığının altında açılır.
4. WISECP’de **Ayarlar → Otomasyon** sayfasını açın ve zamanlanmış görevlerin çalıştığını denetleyin. Modül bilgilerini bu görevlerle yeniler.

## Güncelleme

Yeni sürüm çıkınca modülün ekranında yazar. Yeni dosyayı aynı yerden, **Yeni Eklenti Yükle** ile yükleyin. Kayıtlarınız ve ayarlarınız yerinde kalır.

## Başlarken

1. **Ayarlar**’dan bir hizmetin kaç gün önce listeye gireceğini seçin. Başlangıçta 30 gündür.
2. **Bugün** listesinden bir kayda basın, müşteriyi arayın ve sonucu yazın.
3. Müşteri bir gün için söz verdiyse kayıt o gün listeye geri döner.

## Güvenlik

- Müşterilerinize hiçbir şey göndermez.
- Faturalarınızı ve hizmetlerinizi yalnızca okur.
- Ayrıntılar: [Gizlilik](PRIVACY.md)

Sorular için: merhaba@domatesli.com

WISECP, sahibinin tescilli markasıdır. Dalında bağımsız bir üründür, WISECP ile bağlantılı değildir.
