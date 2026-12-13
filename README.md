# Dara Giyim – Satış ve Makbuz Sistemi

Ürün ekleme, satış, raporlama ve WhatsApp üzerinden PDF makbuz gönderme özellikli masaüstü uygulaması (Python + CustomTkinter).

## Özellikler

- **Ürün ekleme ve stok takibi**
- **Satış ekranı**
- **Raporlama:** Satış ve kâr/zarar grafikleri (matplotlib)
- **PDF makbuz:** HTML şablondan otomatik makbuz oluşturma (pdfkit + wkhtmltopdf)
- **WhatsApp ile gönderim:** Makbuzu müşteriye WhatsApp Web üzerinden gönderme (Selenium)

## Kurulum

```bash
git clone https://github.com/Bit4Labs/whatsapp-otomasyonlu-satis-sistemi.git
cd whatsapp-otomasyonlu-satis-sistemi/"entegrasyonlu sistem"
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

### wkhtmltopdf

PDF makbuz oluşturmak için gerekli. Repoya dahil değildir:

1. https://wkhtmltopdf.org/downloads.html adresinden Windows sürümünü indirip kurun.
2. Kurulum klasörünü (`C:\Program Files\wkhtmltopdf`) projenin içine kopyalayın:

```
entegrasyonlu sistem/
└── wkhtmltopdf/
    └── bin/
        └── wkhtmltopdf.exe
```

## Çalıştırma

```bash
python main.py
```

## EXE oluşturma

```bash
python build_exe.py
```

Çıktı `dist/` klasörüne oluşur (repoya eklenmez).

## Ekip

| Geliştirici | GitHub |
|---|---|
| Efe Talha Dolgun | [@EfeTalhaDolgun](https://github.com/EfeTalhaDolgun) |
| Serhan | [@Serhan72](https://github.com/Serhan72) |
| UndrunkenSailor | [@UndrunkenSailor](https://github.com/UndrunkenSailor) |
| Fedaykin | [@Metaton0](https://github.com/Metaton0) |

---

[Bit4Labs](https://github.com/Bit4Labs) ekibi tarafından geliştirilmiştir.
