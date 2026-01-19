CREATE DATABASE Wing1iRestorranDB;
GO

USE Wing1iRestoranDB;
GO

-- Stores system user roles (administrator, chef, cashier, branch manager).
-- It is the main reference table for user authorization.
-- TINYINT is sufficient for ID because there are few roles.
-- NVARCHAR is used to support Turkish/English characters.
CREATE TABLE dbo.tRoller (
    ID  TINYINT IDENTITY(1,1) PRIMARY KEY,
    Adi NVARCHAR(100) NOT NULL UNIQUE
);
GO


-- Stores product categories in the menu (Wings, Burgers, Sauces, Drinks).
-- Used to classify products.
-- SMALLINT is sufficient due to small category count.
-- NVARCHAR supports special characters.
CREATE TABLE dbo.tUrunKategorileri (
    ID  SMALLINT IDENTITY(1,1) PRIMARY KEY,
    Adi NVARCHAR(100) NOT NULL UNIQUE
);
GO


-- Stores all products, their prices, and category relations.
-- Menu management is handled from this table.
-- INT for ID (many products possible),
-- DECIMAL(12,2) for monetary values,
-- NVARCHAR for text fields.
CREATE TABLE dbo.tUrunler (
    ID        INT IDENTITY(1,1) PRIMARY KEY,
    Adi       NVARCHAR(150) NOT NULL UNIQUE,
    Fiyat     DECIMAL(12,2) NOT NULL CHECK (Fiyat >= 0),
    KategoriID SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunKategorileri(ID),
    Aktif     BIT NOT NULL DEFAULT 1
);
GO


-- Stores system staff information (manager, chef, courier, etc.).
-- Used for login and authorization.
-- NVARCHAR for names, CHAR(11) for fixed phone format,
-- RolID is TINYINT referencing the role table.
CREATE TABLE dbo.tKullanicilar (
    ID        INT IDENTITY(1,1) PRIMARY KEY,
    Adi       NVARCHAR(100) NOT NULL,
    Soyadi    NVARCHAR(100) NOT NULL,
    Eposta    NVARCHAR(150) NOT NULL UNIQUE
        CHECK (Eposta LIKE '%@%'),
    Tel       CHAR(11) NULL UNIQUE,
    RolID     TINYINT NOT NULL
        FOREIGN KEY REFERENCES dbo.tRoller(ID),
    Aktif     BIT NOT NULL DEFAULT 1,
    KayitTarihi DATETIME2(0) NOT NULL DEFAULT SYSDATETIME()
);


-- Stores all stock items in the central kitchen.
-- Acts as the main warehouse for branch transfers.
-- DECIMAL(12,3) supports fractional units (kg, liters, pieces).
CREATE TABLE dbo.tCentralKitchenStok (
    ID      BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID  INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    Miktar  DECIMAL(12,3) NOT NULL CHECK (Miktar > 0),
    Birim   NVARCHAR(20) NOT NULL DEFAULT N'Piece'
);
GO


-- Manages all restaurant branches (Istanbul, Ankara, etc.).
-- Branch address, city, and active status are stored here.
-- NVARCHAR for text fields, SMALLINT for branch ID.
CREATE TABLE dbo.tBranches (
    ID    SMALLINT IDENTITY(1,1) PRIMARY KEY,
    Adi   NVARCHAR(150) NOT NULL UNIQUE,
    Sehir NVARCHAR(100) NULL,
    Adres NVARCHAR(250) NULL,
    Aktif BIT NOT NULL DEFAULT 1
);
GO


-- Stores local stock data for each branch.
-- Each branch has its own product quantities.
CREATE TABLE dbo.tBranchStok (
    ID     BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    BranchID SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tBranches(ID),
    Miktar DECIMAL(12,3) NOT NULL CHECK (Miktar > 0)
);
GO


-- Stores stock transfers from the central kitchen to branches.
-- Creator user, date, and description are recorded.
CREATE TABLE dbo.tTransfers (
    ID       BIGINT IDENTITY(1,1) PRIMARY KEY,
    OlusturanUserID INT NOT NULL FOREIGN KEY REFERENCES dbo.tKullanicilar(ID),
    Tarih    DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Aciklama NVARCHAR(250) NULL
);
GO


-- Stores products and quantities within each transfer.
-- One transfer may contain multiple products.
CREATE TABLE dbo.tTransferItems (
    ID       BIGINT IDENTITY(1,1) PRIMARY KEY,
    TransferID BIGINT NOT NULL FOREIGN KEY REFERENCES dbo.tTransfers(ID),
    UrunID     INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    Miktar     DECIMAL(12,3) NOT NULL CHECK (Miktar > 0)
);
GO


-- Stores restaurant workers (chef, courier, staff).
-- Salary and job role information are included.
CREATE TABLE dbo.tIsciler (
    ID   INT IDENTITY(1,1) PRIMARY KEY,
    Adi  NVARCHAR(150) NOT NULL,
    Gorev NVARCHAR(100) NULL,
    Maas DECIMAL(12,2) NULL
);
GO


-- Stores all financial expenses for accounting purposes
-- (invoices, purchases, expenses, bonuses, etc.).
CREATE TABLE dbo.tOdemeler (
    ID  BIGINT IDENTITY(1,1) PRIMARY KEY,
    Tarih DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Tutar DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0),
    Aciklama NVARCHAR(250) NULL
);
GO


-- Stores salary payments made to workers.
-- Linked to tIsciler via IsciID.
-- Ay column represents the salary month.
CREATE TABLE dbo.tMaasOdemeleri (
    ID     BIGINT IDENTITY(1,1) PRIMARY KEY,
    IsciID INT NOT NULL FOREIGN KEY REFERENCES dbo.tIsciler(ID),
    Ay     DATE NOT NULL DEFAULT SYSDATETIME(),
    Tutar  DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0)
);
GO


-- Stores product sales made at restaurant branches.
-- Includes product, branch, quantity, and revenue.
-- Profit is automatically calculated (example: 25% margin).
CREATE TABLE dbo.tSatislar (
    ID        BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID    INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    BranchID  SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tBranches(ID),
    Tarih     DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Tutar     DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0),
    Miktar    DECIMAL(12,3) NOT NULL CHECK (Miktar > 0),
    KarTutar  AS (Tutar * 0.25) PERSISTED,
    Aciklama  NVARCHAR(200) NULL
);


-- Insert system roles
INSERT INTO dbo.tRoller (Adi) VALUES
(N'Yönetici'),
(N'Aşçı'),
(N'Kasiyer'),
(N'Sürücü'),
(N'Muhasebe');

-- Display all roles
SELECT * FROM tRoller;

-- Insert product categories
INSERT INTO dbo.tUrunKategorileri (Adi) VALUES
(N'Tavuk Ürünleri'),
(N'Yan Ürünler'),
(N'İçecekler'),
(N'Tatlılar'),
(N'Soslar');

-- Insert products
INSERT INTO dbo.tUrunler (Adi, Fiyat, KategoriID) VALUES
(N'Hot Wings', 120.50, 1),
(N'Cola 1L', 35.00, 3),
(N'Patates Kızartması', 75.25, 2),
(N'Sufle', 90.00, 4),
(N'BBQ Sos', 25.75, 5);

-- Insert system users
INSERT INTO dbo.tKullanicilar (Adi, Soyadi, Eposta, Tel, RolID) VALUES
(N'Emrah', N'Aydemir', N'emrah@example.com', '5550000001', 1),
(N'Ayşe',  N'Yılmaz',  N'ayse@example.com',  NULL, 2),
(N'Canan', N'Bozok',   N'canan@example.com', '5550000002', 3),
(N'Ali',   N'Bozkurt', N'ali@example.com',   '5550000003', 4),
(N'Necip', N'Kara',    N'necip@example.com', '5550000004', 5);

-- Insert central kitchen stock
INSERT INTO dbo.tCentralKitchenStok (UrunID, Miktar, Birim) VALUES
(1, 200, N'Adet'),
(2, 50,  N'Adet'),
(3, 120, N'Kg'),
(4, 30,  N'Adet'),
(5, 75,  N'Adet');

-- Insert branches
INSERT INTO dbo.tBranches (Adi, Sehir, Adres) VALUES
(N'Wingi - Mavi Durak', N'Sakarya', N'Serdivan Mah. 10'),
(N'Wingi - Adapazarı',  N'Sakarya', NULL),
(N'Wingi - İstanbul',  N'İstanbul', N'Kadıköy'),
(N'Wingi - Bursa',     N'Bursa',     N'Osmangazi'),
(N'Wingi - Antalya',   N'Antalya',   NULL);

-- Insert branch stock
INSERT INTO dbo.tBranchStok (UrunID, BranchID, Miktar) VALUES
(1, 1, 40),
(2, 1, 10),
(3, 2, 60),
(4, 3, 15),
(5, 4, 25);

-- Insert stock transfer
INSERT INTO dbo.tTransfers (OlusturanUserID, Tarih, Aciklama)
VALUES (1, SYSDATETIME(), N'Mutfaktan şubeye sevk');

-- Insert transfer items
INSERT INTO dbo.tTransferItems (TransferID, UrunID, Miktar) VALUES
(1, 1, 80),
(1, 2, 20),
(1, 3, 50),
(1, 5, 30),
(1, 4, 10);

-- Insert expense record
INSERT INTO dbo.tOdemeler (Tarih, Tutar, Aciklama)
VALUES (SYSDATETIME(), 50000, N'Ekipman alımı');

-- Insert employees
INSERT INTO dbo.tIsciler (Adi, Gorev, Maas) VALUES
(N'Ziyad',    N'Aşçı',     28000),
(N'Hozaifa',  N'Kasiyer',  24000),
(N'Abdullah', N'Sürücü',   22000),
(N'Elçin',    N'Muhasebe', 26000),
(N'Meryem',   N'Aşçı',     30000);

-- Insert salary payments
INSERT INTO dbo.tMaasOdemeleri (IsciID, Ay, Tutar) VALUES
(1, '2025-10-01', 28000),
(2, '2025-10-01', 24000),
(3, '2025-10-01', 22000),
(4, '2025-10-01', 26000),
(5, '2025-10-01', 30000);

-- Insert sales records
INSERT INTO dbo.tSatislar (UrunID, BranchID, Tutar, Miktar, Tarih) VALUES
(1, 1, 2000, 10, '2024-01-05'),
(1, 1, 3000, 15, '2024-02-10'),
(1, 1, 1500,  5, '2024-03-12'),
(1, 1, 800,   5, '2024-03-15');

Data Cleanup (Delete Order Respecting Foreign Keys)

-- 1) First, delete records from child tables
DELETE FROM dbo.tTransferItems;
DELETE FROM dbo.tSatislar;
DELETE FROM dbo.tMaasOdemeleri;
DELETE FROM dbo.tBranchStok;
DELETE FROM dbo.tCentralKitchenStok;

-- 2) Then delete transaction-level tables
DELETE FROM dbo.tTransfers;
DELETE FROM dbo.tOdemeler;

-- 3) Finally, delete main reference tables
DELETE FROM dbo.tIsciler;
DELETE FROM dbo.tKullanicilar;
DELETE FROM dbo.tBranches;
DELETE FROM dbo.tUrunler;
DELETE FROM dbo.tUrunKategorileri;
DELETE FROM dbo.tRoller;

Views (Virtual Tables)

-- Views convert frequently used queries into virtual tables.
-- They improve security, simplify reporting, and enhance performance.

CREATE VIEW dbo.vw_KullanicilarVeRolleri AS
SELECT 
    k.ID,
    k.Adi,
    k.Soyadi,
    r.Adi AS RolAdi,
    k.KayitTarihi,
    k.Aktif
FROM dbo.tKullanicilar k
JOIN dbo.tRoller r ON r.ID = k.RolID;

CREATE VIEW dbo.vAktifUrunler AS
SELECT 
    ID, Adi, Fiyat, KategoriID, Aktif
FROM dbo.tUrunler
WHERE Aktif = 1;

CREATE VIEW dbo.vGunlukSatislar AS
SELECT 
    ID,
    UrunID,
    BranchID,
    CAST(Tarih AS DATE) AS SatisTarihi,
    Tutar,
    Miktar,
    KarTutar,
    Aciklama
FROM dbo.tSatislar;

CREATE VIEW dbo.vUrunlerVeKategoriler AS
SELECT 
    u.ID AS UrunID,
    u.Adi AS UrunAdi,
    u.Fiyat,
    k.Adi AS KategoriAdi,
    u.Aktif
FROM dbo.tUrunler u
JOIN dbo.tUrunKategorileri k ON k.ID = u.KategoriID;

CREATE VIEW dbo.vSubeStokOzet AS
SELECT 
    b.ID AS BranchID,
    b.Adi AS SubeAdi,
    SUM(s.Miktar) AS ToplamStok
FROM dbo.tBranchStok s
JOIN dbo.tBranches b ON b.ID = s.BranchID
GROUP BY b.ID, b.Adi;

CREATE VIEW dbo.vMaasOdemeleri AS
SELECT 
    m.ID AS OdemeID,
    i.Adi AS IsciAdi,
    i.Gorev,
    m.Ay,
    m.Tutar
FROM dbo.tMaasOdemeleri m
JOIN dbo.tIsciler i ON i.ID = m.IsciID;

Indexes (Performance Optimization)

-- Indexes work like a book index: they speed up searching and filtering.
-- Without indexes, SQL Server must scan the entire table.

-- Index for fast email-based user searches
CREATE INDEX IX_tKullanicilar_Eposta
ON dbo.tKullanicilar (Eposta);

-- Index for category-based product filtering
CREATE INDEX IX_KategoriID
ON dbo.tUrunler (KategoriID);

-- Composite index for branch + product stock queries
CREATE INDEX IX_BranchID_UrunID
ON dbo.tBranchStok (BranchID, UrunID);

-- Index for product-based sales reports
CREATE INDEX IX_UrunID
ON dbo.tSatislar (UrunID);


Daily Profit Report

-- Lists daily total profit
SELECT 
    CAST(s.Tarih AS DATE) AS Day,
    SUM(s.KarTutar) AS DailyProfit
FROM dbo.tSatislar s
GROUP BY CAST(s.Tarih AS DATE)
ORDER BY Day;


Monthly Average Profit & Below-Average Months

-- Calculates monthly profit and lists months below the average
WITH MonthlyProfit AS (
    SELECT 
        YEAR(Tarih) AS Year,
        MONTH(Tarih) AS Month,
        SUM(KarTutar) AS TotalProfit
    FROM dbo.tSatislar
    GROUP BY YEAR(Tarih), MONTH(Tarih)
),
AverageProfit AS (
    SELECT AVG(TotalProfit) AS AvgProfit
    FROM MonthlyProfit
)
SELECT 
    m.Year,
    m.Month,
    m.TotalProfit,
    a.AvgProfit
FROM MonthlyProfit m
CROSS JOIN AverageProfit a
WHERE m.TotalProfit < a.AvgProfit
ORDER BY m.Year, m.Month;


Loss-Making Products

-- Add cost column
ALTER TABLE dbo.tSatislar
ADD Maliyet DECIMAL(12,2) NULL;

-- Artificially increase cost to simulate loss
UPDATE dbo.tSatislar
SET Maliyet = Tutar + 50;

-- List products sold at a loss
SELECT 
    s.ID,
    u.Adi AS ProductName,
    s.Tutar,
    s.Maliyet,
    (s.Tutar - s.Maliyet) AS Profit,
    s.Tarih
FROM dbo.tSatislar s
JOIN dbo.tUrunler u ON u.ID = s.UrunID
WHERE s.Maliyet > s.Tutar;


Top-Selling Product

-- Lists the most sold product by quantity
SELECT TOP 1
    u.Adi AS ProductName,
    SUM(s.Miktar) AS TotalQuantitySold
FROM dbo.tSatislar s
JOIN dbo.tUrunler u ON u.ID = s.UrunID
GROUP BY u.Adi
ORDER BY SUM(s.Miktar) DESC;


Stored Procedures

-- 1) Get active products
CREATE PROCEDURE dbo.prAktifUrunleriGetir
AS
BEGIN
    SELECT ID, Adi, Fiyat, KategoriID
    FROM dbo.tUrunler
    WHERE Aktif = 1;
END;
GO

-- 2) Insert a new sale safely using parameters
CREATE PROCEDURE dbo.prSatisEkle
    @UrunID INT,
    @BranchID SMALLINT,
    @Tutar DECIMAL(12,2),
    @Miktar DECIMAL(12,3),
    @Aciklama NVARCHAR(200) = NULL
AS
BEGIN
    INSERT INTO dbo.tSatislar (UrunID, BranchID, Tutar, Miktar, Aciklama)
    VALUES (@UrunID, @BranchID, @Tutar, @Miktar, @Aciklama);
END;
GO

-- 3) Get daily sales by date
CREATE PROCEDURE dbo.prGunlukSatislariGetir
    @Gun DATE
AS
BEGIN
    SELECT 
        s.ID,
        u.Adi AS ProductName,
        b.Adi AS BranchName,
        s.Tarih,
        s.Miktar,
        s.Tutar,
        s.KarTutar
    FROM dbo.tSatislar s
    JOIN dbo.tUrunler u ON u.ID = s.UrunID
    JOIN dbo.tBranches b ON b.ID = s.BranchID
    WHERE CAST(s.Tarih AS DATE) = @Gun;
END;
GO

-- 4) Get top-selling product
CREATE PROCEDURE dbo.prEnCokSatilanUrunuGetir
AS
BEGIN
    SELECT TOP 1
        u.Adi AS ProductName,
        SUM(s.Miktar) AS TotalQuantity
    FROM dbo.tSatislar s
    JOIN dbo.tUrunler u ON u.ID = s.UrunID
    GROUP BY u.Adi
    ORDER BY SUM(s.Miktar) DESC;
END;
GO

-- 5) Update product price
CREATE PROCEDURE dbo.prUrunFiyatGuncelle
    @UrunID INT,
    @YeniFiyat DECIMAL(12,2)
AS
BEGIN
    UPDATE dbo.tUrunler
    SET Fiyat = @YeniFiyat
    WHERE ID = @UrunID;
END;
GO







CREATE DATABASE Wing1iRestorranDB;
GO

USE Wing1iRestoranDB;
GO

-- Stores system user roles (administrator, chef, cashier, branch manager).
-- It is the main reference table for user authorization.
-- TINYINT is sufficient for ID because there are few roles.
-- NVARCHAR is used to support Turkish/English characters.
CREATE TABLE dbo.tRoller (
    ID  TINYINT IDENTITY(1,1) PRIMARY KEY,
    Adi NVARCHAR(100) NOT NULL UNIQUE
);
GO


-- Stores product categories in the menu (Wings, Burgers, Sauces, Drinks).
-- Used to classify products.
-- SMALLINT is sufficient due to small category count.
-- NVARCHAR supports special characters.
CREATE TABLE dbo.tUrunKategorileri (
    ID  SMALLINT IDENTITY(1,1) PRIMARY KEY,
    Adi NVARCHAR(100) NOT NULL UNIQUE
);
GO


-- Stores all products, their prices, and category relations.
-- Menu management is handled from this table.
-- INT for ID (many products possible),
-- DECIMAL(12,2) for monetary values,
-- NVARCHAR for text fields.
CREATE TABLE dbo.tUrunler (
    ID        INT IDENTITY(1,1) PRIMARY KEY,
    Adi       NVARCHAR(150) NOT NULL UNIQUE,
    Fiyat     DECIMAL(12,2) NOT NULL CHECK (Fiyat >= 0),
    KategoriID SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunKategorileri(ID),
    Aktif     BIT NOT NULL DEFAULT 1
);
GO


-- Stores system staff information (manager, chef, courier, etc.).
-- Used for login and authorization.
-- NVARCHAR for names, CHAR(11) for fixed phone format,
-- RolID is TINYINT referencing the role table.
CREATE TABLE dbo.tKullanicilar (
    ID        INT IDENTITY(1,1) PRIMARY KEY,
    Adi       NVARCHAR(100) NOT NULL,
    Soyadi    NVARCHAR(100) NOT NULL,
    Eposta    NVARCHAR(150) NOT NULL UNIQUE
        CHECK (Eposta LIKE '%@%'),
    Tel       CHAR(11) NULL UNIQUE,
    RolID     TINYINT NOT NULL
        FOREIGN KEY REFERENCES dbo.tRoller(ID),
    Aktif     BIT NOT NULL DEFAULT 1,
    KayitTarihi DATETIME2(0) NOT NULL DEFAULT SYSDATETIME()
);


-- Stores all stock items in the central kitchen.
-- Acts as the main warehouse for branch transfers.
-- DECIMAL(12,3) supports fractional units (kg, liters, pieces).
CREATE TABLE dbo.tCentralKitchenStok (
    ID      BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID  INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    Miktar  DECIMAL(12,3) NOT NULL CHECK (Miktar > 0),
    Birim   NVARCHAR(20) NOT NULL DEFAULT N'Piece'
);
GO


-- Manages all restaurant branches (Istanbul, Ankara, etc.).
-- Branch address, city, and active status are stored here.
-- NVARCHAR for text fields, SMALLINT for branch ID.
CREATE TABLE dbo.tBranches (
    ID    SMALLINT IDENTITY(1,1) PRIMARY KEY,
    Adi   NVARCHAR(150) NOT NULL UNIQUE,
    Sehir NVARCHAR(100) NULL,
    Adres NVARCHAR(250) NULL,
    Aktif BIT NOT NULL DEFAULT 1
);
GO


-- Stores local stock data for each branch.
-- Each branch has its own product quantities.
CREATE TABLE dbo.tBranchStok (
    ID     BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    BranchID SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tBranches(ID),
    Miktar DECIMAL(12,3) NOT NULL CHECK (Miktar > 0)
);
GO


-- Stores stock transfers from the central kitchen to branches.
-- Creator user, date, and description are recorded.
CREATE TABLE dbo.tTransfers (
    ID       BIGINT IDENTITY(1,1) PRIMARY KEY,
    OlusturanUserID INT NOT NULL FOREIGN KEY REFERENCES dbo.tKullanicilar(ID),
    Tarih    DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Aciklama NVARCHAR(250) NULL
);
GO


-- Stores products and quantities within each transfer.
-- One transfer may contain multiple products.
CREATE TABLE dbo.tTransferItems (
    ID       BIGINT IDENTITY(1,1) PRIMARY KEY,
    TransferID BIGINT NOT NULL FOREIGN KEY REFERENCES dbo.tTransfers(ID),
    UrunID     INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    Miktar     DECIMAL(12,3) NOT NULL CHECK (Miktar > 0)
);
GO


-- Stores restaurant workers (chef, courier, staff).
-- Salary and job role information are included.
CREATE TABLE dbo.tIsciler (
    ID   INT IDENTITY(1,1) PRIMARY KEY,
    Adi  NVARCHAR(150) NOT NULL,
    Gorev NVARCHAR(100) NULL,
    Maas DECIMAL(12,2) NULL
);
GO


-- Stores all financial expenses for accounting purposes
-- (invoices, purchases, expenses, bonuses, etc.).
CREATE TABLE dbo.tOdemeler (
    ID  BIGINT IDENTITY(1,1) PRIMARY KEY,
    Tarih DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Tutar DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0),
    Aciklama NVARCHAR(250) NULL
);
GO


-- Stores salary payments made to workers.
-- Linked to tIsciler via IsciID.
-- Ay column represents the salary month.
CREATE TABLE dbo.tMaasOdemeleri (
    ID     BIGINT IDENTITY(1,1) PRIMARY KEY,
    IsciID INT NOT NULL FOREIGN KEY REFERENCES dbo.tIsciler(ID),
    Ay     DATE NOT NULL DEFAULT SYSDATETIME(),
    Tutar  DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0)
);
GO


-- Stores product sales made at restaurant branches.
-- Includes product, branch, quantity, and revenue.
-- Profit is automatically calculated (example: 25% margin).
CREATE TABLE dbo.tSatislar (
    ID        BIGINT IDENTITY(1,1) PRIMARY KEY,
    UrunID    INT NOT NULL FOREIGN KEY REFERENCES dbo.tUrunler(ID),
    BranchID  SMALLINT NOT NULL FOREIGN KEY REFERENCES dbo.tBranches(ID),
    Tarih     DATETIME2(0) NOT NULL DEFAULT SYSDATETIME(),
    Tutar     DECIMAL(12,2) NOT NULL CHECK (Tutar >= 0),
    Miktar    DECIMAL(12,3) NOT NULL CHECK (Miktar > 0),
    KarTutar  AS (Tutar * 0.25) PERSISTED,


    
    Aciklama  NVARCHAR(200) NULL
);
