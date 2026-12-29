# Northwind SQL Queries

Bu depo, **Northwind** örnek veritabanı üzerinde çalıştırılan 25 temel ve orta seviye SQL sorgusunu, kısa açıklamalarını ve örnek kullanım notlarını içerir. Sorgular ağırlıklı olarak **T-SQL (SQL Server)** uyumlu kurgulanmıştır.

> **Not:** `TOP`, köşeli parantezli tablo adları (`[Order Details]`) ve metin birleştirme (`+`) ifadeleri PostgreSQL veya MySQL gibi sistemlerde küçük uyarlamalar gerektirebilir.

## İçindekiler

- [Repo Yapısı ve Kullanım](#repo-yapısı-ve-kullanım)
- [Sorgular (1–25)](#sorgular-125)
  - [1–10: Temel Seçim, Filtreleme ve Sayım](#110-temel-seçim-filtreleme-ve-sayım)
  - [11–16: Metin İşlemleri, NULL Kontrolü ve Sıralama](#1116-metin-i̇şlemleri-null-kontrolü-ve-sıralama)
  - [17–21: Alt Sorgular, Stok Analizi ve Gruplama](#1721-alt-sorgular-stok-analizi-ve-gruplama)
  - [22–25: JOIN ve Çoklu Tablo Raporları](#2225-join-ve-çoklu-tablo-raporları)

## Repo Yapısı ve Kullanım

1. Veritabanı ortamınızda **Northwind** şemasının yüklü olduğundan emin olun.
2. Depodaki `.sql` dosyalarını SSMS, Azure Data Studio veya tercih ettiğiniz SQL istemcisinde açın.
3. İlgili sorguyu seçip çalıştırın (`F5` / Execute).

---

## Sorgular (1–25)

### 1–10: Temel Seçim, Filtreleme ve Sayım

#### 1. Ürün Adı ve Birim Başına Miktar
`Products` tablosundan ürün adı (`ProductName`) ve paket/birim başına miktar (`QuantityPerUnit`) bilgisini getirir.

```sql
SELECT ProductName, QuantityPerUnit
FROM Products;
