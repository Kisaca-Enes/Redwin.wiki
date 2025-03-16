Redwin Wiki
Genel Bakış

Redwin PowerShell komutlarını şifrelemek ve obfuskasyon yapmak malware ler üretmek ve hackerin işini kolaylaştırmak için kullanılan bir araçtır. Bu araç, güvenlik testlerinde kullanılan zararlı kodların tespit edilmesini zorlaştırır. XOR şifrelemesi, Base64 kodlama ve karmaşık değişken isimlendirme teknikleriyle, kullanıcıların girilen komutları gizler. Aynı zamanda, güvenlik yazılımlarını geçmek ve güvenliği test etmek amacıyla obfuskasyon yapılır.
1. PowerShell Payload & Socket Server

Bu kod, belirli bir IP adresi ve port üzerinde bir PowerShell payload listesi sunan bir sunucu oluşturur. Sunucu, istemcilerle bağlantı kurar, gelen veriyi alır ve kullanıcı tarafından verilen PowerShell komutunu istemciye gönderir. Ayrıca, bağlantıdan gelen yanıtı ekrana yazdırır.

Kod Açıklaması:

    socket: Bu modül, istemci ve sunucu arasındaki iletişim için kullanılır.
    pyload: Bu değişken, sunucuda gösterilecek olan PowerShell payload komutlarının listesini içerir.
    start_server(): Sunucunun başlatılmasını sağlayan ana fonksiyon.
        server_socket.bind(): Belirtilen IP adresi ve port ile sunucu başlatılır.
        server_socket.listen(5): Sunucu, istemci bağlantılarını kabul etmeye başlar.
        Kullanıcıdan alınan komut, client_socket.sendall(command.encode()) ile istemciye gönderilir.

2. Payload Obfuscator with XOR Encryption and Base64 Encoding

Bu araç, kullanıcıdan alınan PowerShell komutlarını şifreleyerek obfuskasyon yapar. Komut, önce XOR şifrelemesiyle gizlenir, ardından Base64 formatında kodlanır ve obfuskasyon sağlamak için değişken isimleri rastgele oluşturulur. Bu işlem sonucunda, kullanıcı komutları zararlı yazılımlar tarafından tespit edilmeyecek şekilde gizlenmiş olur.

Kod Açıklaması:

    random_var(): Rastgele değişken isimleri oluşturur. Bu isimler PowerShell komutlarının okunabilirliğini azaltır.
    xor_encrypt(): Verilen veriyi XOR şifrelemesiyle şifreler.
    base64_encode(): Şifrelenmiş veriyi Base64 formatında kodlar.
    split_string(): Base64 kodlanmış veriyi parçalar halinde sunar.
    generate_payload(): Kullanıcı tarafından sağlanan komutu XOR şifrelemesi ve Base64 kodlaması ile gizler. Ardından, gizli komut PowerShell'e obfuskasyon eklenerek formatlanır.

Kullanım Talimatları
1. PowerShell Payload & Socket Server

    Adım 1: Sunucuyu başlatmak için aracı açtığınızda winploit yerinde aşağıdaki komutu çalıştırın:

    /connect

    Adım 2: Sunucu, belirtilen IP adresi ve port üzerinden istemcilerle bağlantı kuracaktır. İstemciye göndermek istediğiniz PowerShell komutlarını yazabilirsiniz.

    Notlar:
        Sunucu, gelen her bağlantıyı kabul eder ve kullanıcıdan gelen komutları istemciye iletir.
        Bu kod, ağ üzerinden zararlı payload’ların iletilmesi için kullanılan bir yapıdır. Bu nedenle dikkatle kullanılmalıdır.

2. Payload Obfuscator with XOR Encryption and Base64 Encoding

    Adım 1:komut satırında araçta aşağıdaki komutu çalıştırarak özeliği başlatın:

    /bypass

    Adım 2: Ekrana, PowerShell komutunu girmeniz için bir istem çıkacaktır. Komutunuzu yazın ve Enter tuşuna basın.

    Adım 3: Obfuskasyon işlemi tamamlandığında, PowerShell payload’ınız şifrelenmiş ve obfuskasyon yapılmış bir şekilde ekranda gösterilecektir. Bu şifreli komutu kullanabilirsiniz.

Özellikler
1. PowerShell Payload Listesi

Sunucu tarafında, bir dizi pre-configured PowerShell payload’ı bulunmaktadır. Bu payload’lar, ağ bilgilerini, sistem bilgilerini alabilir, Wi-Fi şifrelerini yakalayabilir, ekran görüntüsü alabilir, reverse shell oluşturabilir ve daha birçok zararlı işlem gerçekleştirebilir.
2. XOR Şifrelemesi

Payload içeriği, belirli bir anahtar kullanılarak XOR şifrelemesiyle gizlenir. Bu, zararlı yazılımın tespit edilmesini zorlaştırır.
3. Base64 Kodlama

Şifrelenmiş veriler Base64 formatında kodlanarak daha da gizlenir. Base64, şifreli verinin okunabilir bir formata dönüştürülmesini sağlar.
4. Obfuskasyon

Lolbin:
/lolbin yazarak  araç tan lolbin ler alailirsiniz hangi kullanım amacı ile ilgili olduğunuda size belirtir daha fazla ekliycektim ama kafa karıstırıcı olur mu diye düşündüm.

Avbypass:
şu an demoda ancak  yine de edr ve amsi bypass eklendi /avbypass ile bakabilirsiniz

Mlawares:
/mlawares ile malwarwew türlerini kullanımlarını görebilir

/ set (malware):
bununla malware nizi seçip araç size yazdırabilir

Karmaşık değişken isimlendirmeleri ve kod bölme işlemleri ile PowerShell komutları obfuskasyon yapılır, böylece güvenlik yazılımları ve manuel denetimler tarafından anlaşılması zorlaştırılır.
Kullanıcı Geri Bildirimleri

Bu araç, sızma testi ve güvenlik araştırmaları için faydalı olabilir, ancak etik dışı amaçlarla kullanılmamalıdır. Her zaman güvenlik testlerinizi izin alarak ve yasal sınırlar içinde gerçekleştirmeniz gerekmektedir.