# Temel Özellikler
* CustomerGuid: Her müşteriye benzersiz bir GUID atanır, bu da müşterinin sistemde benzersiz bir şekilde tanımlanmasını sağlar.
* Username ve Email: Müşterinin giriş yapabilmesi ve iletişim kurulabilmesi için gerekli olan temel bilgilerdir.
* FirstName ve LastName: Müşterinin adı ve soyadı.
* DateOfBirth ve Gender: Müşterinin doğum tarihi ve cinsiyeti, kişiselleştirilmiş hizmetler sunmak için kullanılabilir.
* Address Bilgileri: Müşterinin sokak adresi, şehir, posta kodu gibi konum bilgileri.

# İleri Düzey Özellikler
* VatNumber ve VatNumberStatusId: Müşterinin vergi numarası ve durum bilgisi, vergi işlemlerinin yönetiminde önemlidir.
* TimeZoneId: Müşterinin zaman dilimi bilgisi, doğru zamanlama ve iletişim için kritik öneme sahiptir.
* CustomCustomerAttributesXML: Müşteriye özel niteliklerin saklandığı XML formatındaki veri, esneklik sağlar.
* CurrencyId ve LanguageId: Müşterinin tercih ettiği para birimi ve dil bilgisi, global e-ticaret platformları için önemlidir.
* IsTaxExempt ve AffiliateId: Vergiden muaf olup olmadığı ve bağlı kuruluş kimliği gibi iş yönetiminde önemli olan diğer bilgiler.

# Performans ve Güvenlik
* HasShoppingCartItems: Müşterinin alışveriş sepetinde ürün olup olmadığını belirten özellik, performans optimizasyonu sağlar.
* FailedLoginAttempts ve CannotLoginUntilDateUtc: Başarısız giriş denemeleri ve hesap kilitlenme süreleri, güvenliği artırır.
* Active ve Deleted: Müşterinin aktif olup olmadığını ve silinip silinmediğini gösteren özellikler, hesap yönetiminde kullanılır.