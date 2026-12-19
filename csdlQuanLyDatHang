CREATE DATABASE QuanLyDatHang;
GO
USE QuanLyDatHang;
GO
CREATE TABLE NHACUNGCAP 
(
    MACONGTY CHAR(10) NOT NULL,
    TENCONGTY NVARCHAR(100) NOT NULL,
    TENGIAODICH NVARCHAR(100) NOT NULL,
    DIACHI NVARCHAR(200) NOT NULL,
    DIENTHOAI VARCHAR(15) NOT NULL,
    FAX VARCHAR(15) NULL,
    EMAIL VARCHAR(100) NOT NULL,
    
    CONSTRAINT PK_NHACUNGCAP PRIMARY KEY (MACONGTY),
    CONSTRAINT UQ_NHACUNGCAP_MACONGTY UNIQUE (MACONGTY),
    CONSTRAINT CK_NHACUNGCAP_EMAIL CHECK (EMAIL LIKE '%@%.%')
);
GO
CREATE TABLE LOAIHANG 
(
    MALOAIHANG CHAR(10) NOT NULL,
    TENLOAIHANG NVARCHAR(100) NOT NULL,
    
    CONSTRAINT PK_LOAIHANG PRIMARY KEY (MALOAIHANG),
    CONSTRAINT UQ_LOAIHANG_MALOAIHANG UNIQUE (MALOAIHANG)
);
GO
CREATE TABLE MATHANG 
(
    MAHANG CHAR(10) NOT NULL,
    TENHANG NVARCHAR(100) NOT NULL,
    MACONGTY CHAR(10) NOT NULL, 
    MALOAIHANG CHAR(10) NOT NULL, 
    SOLUONG DECIMAL(10,2) NOT NULL,
    DONVITINH NVARCHAR(30) NOT NULL,
    GIAHANG DECIMAL(18,2) NOT NULL,
    
    CONSTRAINT PK_MATHANG PRIMARY KEY (MAHANG),
    CONSTRAINT UQ_MATHANG_MAHANG UNIQUE (MAHANG),
    CONSTRAINT CK_MATHANG_SOLUONG CHECK (SOLUONG >= 0),
    CONSTRAINT CK_MATHANG_GIAHANG CHECK (GIAHANG >= 0),
    CONSTRAINT FK_MATHANG_NHACUNGCAP FOREIGN KEY (MACONGTY) REFERENCES NHACUNGCAP(MACONGTY),
    CONSTRAINT FK_MATHANG_LOAIHANG FOREIGN KEY (MALOAIHANG) REFERENCES LOAIHANG(MALOAIHANG)
);
GO
CREATE TABLE NHANVIEN 
(
    MANHANVIEN CHAR(10) NOT NULL,
    HO NVARCHAR(30) NOT NULL,
    TEN NVARCHAR(30) NOT NULL,
    NGAYSINH DATE NOT NULL,
    NGAYLAMVIEC DATE NOT NULL,
    DIACHI NVARCHAR(200) NOT NULL,
    DIENTHOAI VARCHAR(15) NOT NULL,
    LUONGCOBAN DECIMAL(18,2) NOT NULL,
    PHUCAP DECIMAL(18,2) NOT NULL,
    
    CONSTRAINT PK_NHANVIEN PRIMARY KEY (MANHANVIEN),
    CONSTRAINT UQ_NHANVIEN_MANHANVIEN UNIQUE (MANHANVIEN),
    CONSTRAINT CK_NHANVIEN_LUONGCOBAN CHECK (LUONGCOBAN >= 0),
    CONSTRAINT CK_NHANVIEN_PHUCAP CHECK (PHUCAP >= 0)
);
GO
CREATE TABLE KHACHHANG 
(
    MAKHACHHANG CHAR(10) NOT NULL,
    TENCONGTY NVARCHAR(100) NOT NULL,
    TENGIAODICH NVARCHAR(100) NOT NULL,
    DIACHI NVARCHAR(200) NOT NULL,
    EMAIL VARCHAR(100) NOT NULL,
    DIENTHOAI VARCHAR(15) NOT NULL,
    FAX VARCHAR(15) NULL,
    
    CONSTRAINT PK_KHACHHANG PRIMARY KEY (MAKHACHHANG),
    CONSTRAINT UQ_KHACHHANG_MAKHACHHANG UNIQUE (MAKHACHHANG),
    CONSTRAINT CK_KHACHHANG_EMAIL CHECK (EMAIL LIKE '%@%.%')
);
GO
CREATE TABLE DONDATHANG 
(
    SOHOADON CHAR(10) NOT NULL,
    MAKHACHHANG CHAR(10) NOT NULL,
    MANHANVIEN CHAR(10) NOT NULL,
    NGAYDATHANG DATE NOT NULL,
    NGAYGIAOHANG DATE NOT NULL,
    NGAYCHUYENHANG DATE NOT NULL,
    NOIGIAOHANG NVARCHAR(200) NOT NULL,
    
    CONSTRAINT PK_DONDATHANG PRIMARY KEY (SOHOADON),
    CONSTRAINT UQ_DONDATHANG_SOHOADON UNIQUE (SOHOADON),
    CONSTRAINT FK_DONDATHANG_KHACHHANG FOREIGN KEY (MAKHACHHANG) REFERENCES KHACHHANG(MAKHACHHANG),
    CONSTRAINT FK_DONDATHANG_NHANVIEN FOREIGN KEY (MANHANVIEN) REFERENCES NHANVIEN(MANHANVIEN)
);
GO
CREATE TABLE CHITIETDATHANG 
(
    SOHOADON CHAR(10) NOT NULL,
    MAHANG CHAR(10) NOT NULL,
    GIABAN DECIMAL(18,2) NOT NULL,
    SOLUONG DECIMAL(10,2) NOT NULL,
    MUCGIAMGIA DECIMAL(5,2) NOT NULL,
    CONSTRAINT PK_CHITIETDATHANG PRIMARY KEY (SOHOADON, MAHANG),
    CONSTRAINT CK_CHITIETDATHANG_GIABAN CHECK (GIABAN >= 0),
    CONSTRAINT CK_CHITIETDATHANG_SOLUONG CHECK (SOLUONG > 0),
    CONSTRAINT CK_CHITIETDATHANG_MUCGIAMGIA CHECK (MUCGIAMGIA >= 0 AND MUCGIAMGIA <= 100),
    CONSTRAINT FK_CHITIETDATHANG_DONDATHANG FOREIGN KEY (SOHOADON) REFERENCES DONDATHANG(SOHOADON),
    CONSTRAINT FK_CHITIETDATHANG_MATHANG FOREIGN KEY (MAHANG) REFERENCES MATHANG(MAHANG)
);
GO
--a--
ALTER TABLE CHITIETDATHANG
    ADD CONSTRAINT DF_CHITIETDATHANG_SOLUONG DEFAULT 1 FOR SOLUONG,
    CONSTRAINT DF_CHITIETDATHANG_MUCGIAMGIA DEFAULT 0 FOR MUCGIAMGIA
--b--
ALTER TABLE DONDATHANG
    ADD CONSTRAINT CK_DONDATHANG_NGAYGIAOHANG CHECK(NGAYGIAOHANG >= NGAYDATHANG),
    CONSTRAINT CK_DONDATHANG_NGAYCHUYENHANG CHECK(NGAYCHUYENHANG >= NGAYDATHANG)
--c--
ALTER TABLE NHANVIEN
ADD CONSTRAINT CK_NHANVIEN_TUOI CHECK 
(
    DATEDIFF(YEAR, NGAYSINH, GETDATE()) - 
    CASE 
        WHEN DATEADD(YEAR, DATEDIFF(YEAR, NGAYSINH, GETDATE()), NGAYSINH) > GETDATE() THEN 1 
        ELSE 0 
    END BETWEEN 18 AND 60
);
--d--
ALTER TABLE MATHANG DROP CONSTRAINT FK_MATHANG_NHACUNGCAP;
ALTER TABLE MATHANG DROP CONSTRAINT FK_MATHANG_LOAIHANG;
ALTER TABLE MATHANG
ADD CONSTRAINT FK_MATHANG_NHACUNGCAP FOREIGN KEY (MACONGTY) REFERENCES NHACUNGCAP(MACONGTY) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT FK_MATHANG_LOAIHANG FOREIGN KEY (MALOAIHANG) REFERENCES LOAIHANG(MALOAIHANG) ON DELETE CASCADE ON UPDATE CASCADE;

ALTER TABLE DONDATHANG DROP CONSTRAINT FK_DONDATHANG_KHACHHANG;
ALTER TABLE DONDATHANG DROP CONSTRAINT FK_DONDATHANG_NHANVIEN;
ALTER TABLE DONDATHANG
ADD CONSTRAINT FK_DONDATHANG_KHACHHANG FOREIGN KEY (MAKHACHHANG) REFERENCES KHACHHANG(MAKHACHHANG) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT FK_DONDATHANG_NHANVIEN FOREIGN KEY (MANHANVIEN) REFERENCES NHANVIEN(MANHANVIEN) ON DELETE CASCADE ON UPDATE CASCADE;

ALTER TABLE CHITIETDATHANG DROP CONSTRAINT FK_CHITIETDATHANG_DONDATHANG;
ALTER TABLE CHITIETDATHANG DROP CONSTRAINT FK_CHITIETDATHANG_MATHANG;
ALTER TABLE CHITIETDATHANG
ADD CONSTRAINT FK_CHITIETDATHANG_DONDATHANG FOREIGN KEY (SOHOADON) REFERENCES DONDATHANG(SOHOADON) ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT FK_CHITIETDATHANG_MATHANG FOREIGN KEY (MAHANG) REFERENCES MATHANG(MAHANG) ON DELETE CASCADE ON UPDATE CASCADE;

-- SỬ DỤNG DATABASE QuanLyDatHang ĐỂ NHẬP DỮ LIỆU VÀO CÁC BẢNG--
USE QuanLyDatHang;
GO
-- 1.BẢNG NHACUNGCAP (Không có khóa ngoại, chèn đầu tiên)--
INSERT INTO NHACUNGCAP (MACONGTY, TENCONGTY, TENGIAODICH, DIACHI, DIENTHOAI, FAX, EMAIL)
VALUES 
('NCC01', N'Công ty TNHH Thực phẩm xanh', N'THUCPHAMXANH', N'123 Nguyễn Huệ, Quận 1, TP.HCM', '02838221122', '02838221123', 'contact@thucphamxanh.vn'), 
('NCC02', N'Công ty Cổ phần Công nghệ ABC', N'ABCTECH', N'456 Lê Lợi, Quận Hải Châu, Đà Nẵng', '02363888999', '02363888998', 'support@abctech.com'), 
('NCC03', N'Công ty TNHH Thương mại Vinaco', N'VINACO', N'789 Trần Hưng Đạo, Hoàn Kiếm, Hà Nội', '02439334455', NULL, 'info@vinaco.com.vn'), 
('NCC04', N'Công ty Cổ phần Sữa Miền Trung', N'MTMILK', N'12 Lê Duẩn, Quận Thanh Khê, Đà Nẵng', '02363777888', '02363777889', 'kd@mtmilk.vn'),
('NCC05', N'Công ty TNHH Thiết bị Văn phòng', N'OFFICEDEV', N'99 Điện Biên Phủ, Quận Bình Thạnh, TP.HCM', '02835112233', NULL, 'sales@officedev.vn'),
('NCC06', N'Công ty Cổ phần Giấy Sài Gòn', N'SAIGONPAPER', N'50 Phạm Văn Đồng, Quận Thủ Đức, TP.HCM', '02837223344', '02837223345', 'contact@saigonpaper.com'),
('NCC07', N'Công ty TNHH Điện tử Hòa Bình', N'HOBIELETRIC', N'88 Hoàng Văn Thụ, Quận Tân Bình, TP.HCM', '02838445566', NULL, 'info@hobielec.vn'), 
('NCC08', N'Công ty Cổ phần Nhựa Bình Minh', N'BM_PLASTIC', N'240 Hùng Vương, Quận 5, TP.HCM', '02838556677', '02838556678', 'support@bmplastic.com'), 
('NCC09', N'Công ty TNHH May mặc Th텍 Việt', N'VIETGARMENT', N'15 Nguyễn Trãi, Quận Thanh Xuân, Hà Nội', '02438667788', NULL, 'contact@vietgarment.vn'), 
('NCC10', N'Công ty Cổ phần Hóa chất Miền Nam', N'SOUTHERNCHEM', N'30 Đại lộ Bình Dương, TP. Thủ Dầu Một', '02743889900', '02743889901', 'info@southernchem.vn'); 
GO

-- 2. BẢNG LOAIHANG (Không có khóa ngoại)--
INSERT INTO LOAIHANG (MALOAIHANG, TENLOAIHANG)
VALUES 
('LH01', N'Hàng điện tử'), 
('LH02', N'Thiết bị văn phòng'), 
('LH03', N'Thực phẩm & Đồ uống'), 
('LH04', N'Đồ gia dụng'), 
('LH05', N'Vật liệu xây dựng'), 
('LH06', N'Hóa chất công nghiệp'),
('LH07', N'Hàng dệt may'), 
('LH08', N'Sách & Văn phòng phẩm'),
('LH09', N'Thiết bị y tế'), 
('LH10', N'Đồ chơi trẻ em'); 
GO

-- 3. BẢNG KHACHHANG (Không có khóa ngoại)--

INSERT INTO KHACHHANG (MAKHACHHANG, TENCONGTY, TENGIAODICH, DIACHI, EMAIL, DIENTHOAI, FAX)
VALUES 
('KH01', N'Công ty TNHH Thương mại An Phát', N'ANPHAT', N'10 Nguyễn Văn Linh, Quận Hải Châu, Đà Nẵng', 'anphat@gmail.com', '0905111222', NULL), 
('KH02', N'Công ty Cổ phần Đầu tư Minh Long', N'MINHLONG', N'25 Phan Chu Trinh, Quận Hoàn Kiếm, Hà Nội', 'minhlong@yahoo.com', '0913444555', '0243111222'), 
('KH03', N'Doanh nghiệp Tư nhân Tiến Đạt', N'TIENDAT', N'50 Trường Chinh, Quận Tân Phú, TP.HCM', 'tiendat@outlook.com', '0988777888', NULL), 
('KH04', N'Công ty TNHH Giải pháp Số', N'DIGITSOL', N'102 Tôn Thất Tùng, Quận 1, TP.HCM', 'contact@digitsol.vn', '0903222333', '0283999888'), 
('KH05', N'Công ty Cổ phần XNK Hưng Thịnh', N'HUNGTHINH', N'45 Lê Duẩn, Quận 1, TP.HCM', 'hungthinh@xnk.vn', '0935666777', NULL), 
('KH06', N'Cửa hàng Điện máy Sao Mai', N'SAOMAI', N'89 Nguyễn Trãi, Quận Thanh Xuân, Hà Nội', 'saomai@dienmay.vn', '0978123456', NULL),
('KH07', N'Công ty TNHH Dịch vụ Du lịch Việt', N'VIETTRAVEL', N'190 Pasteur, Quận 3, TP.HCM', 'info@viettravel.com', '0912333444', '0283555666'), 
('KH08', N'Công ty Cổ phần Thực phẩm Quốc tế', N'INTERFOOD', N'12 Đại lộ Bình Dương, TP. Biên Hòa', 'interfood@gmail.com', '0909888999', NULL), 
('KH09', N'Công ty TNHH Xây dựng Địa ốc Phát Đạt', N'PHATDAT', N'33 Nam Kỳ Khởi Nghĩa, Quận 1, TP.HCM', 'phatdat@realestate.vn', '0966555444', '0283444333'), 
('KH10', N'Doanh nghiệp Thương mại Hồng Phát', N'HONGPHAT', N'77 Phan Đình Phùng, Quận Phú Nhuận, TP.HCM', 'hongphat@yahoo.com', '0944111222', NULL); 
GO
-- 4. BẢNG NHANVIEN (Không có khóa ngoại, tuổi hợp lệ từ 18-60)--

INSERT INTO NHANVIEN (MANHANVIEN, HO, TEN, NGAYSINH, NGAYLAMVIEC, DIACHI, DIENTHOAI, LUONGCOBAN, PHUCAP)
VALUES 
('NV01', N'Nguyễn Văn', N'An', '1995-05-12', '2020-01-15', N'15 Lý Tự Trọng, Đà Nẵng', '0905123456', 10000000, 1500000), 
('NV02', N'Trần Thị', N'Bình', '1998-08-20', '2021-03-01', N'20 Hoàng Diệu, Đà Nẵng', '0913456789', 9500000, 1200000), 
('NV03', N'Lê Văn', N'Cường', '1990-11-05', '2018-07-10', N'50 Đống Đa, Hà Nội', '0988111222', 12000000, 2000000), 
('NV04', N'Phạm Thị', N'Dung', '1996-02-14', '2022-05-20', N'100 Pasteur, TP.HCM', '0903333444', 10500000, 1500000),
('NV05', N'Hoàng Văn', N'Em', '1999-09-30', '2023-01-10', N'12 Nguyễn Tất Thành, Đà Nẵng', '0935777888', 8500000, 1000000), 
('NV06', N'Vũ Thị', N'Phương', '1994-07-25', '2019-09-01', N'45 Cầu Giấy, Hà Nội', '0978222333', 11000000, 1800000), 
('NV07', N'Đặng Văn', N'Giang', '1993-12-03', '2017-06-15', N'88 Lê Lợi, TP.HCM', '0912999888', 13000000, 2500000), 
('NV08', N'Bùi Thị', N'Hạnh', '1997-04-18', '2021-11-20', N'30 Phan Chu Trinh, Đà Nẵng', '0966444555', 9000000, 1200000), 
('NV09', N'Ngô Văn', N'Hùng', '1991-06-10', '2016-03-01', N'10 Giải Phóng, Hà Nội', '0944888777', 14000000, 3000000), 
('NV10', N'Dương Thị', N'Mai', '2000-01-01', '2024-02-15', N'60 Nguyễn Huệ, TP.HCM', '0909111333', 8000000, 1000000); 
GO
-- 5. BẢNG MATHANG (Phụ thuộc NHACUNGCAP và LOAIHANG)--

INSERT INTO MATHANG (MAHANG, TENHANG, MACONGTY, MALOAIHANG, SOLUONG, DONVITINH, GIAHANG)
VALUES 
('MH01', N'Laptop Dell Inspiron 15', 'NCC02', 'LH01', 50, N'Cái', 15000000), 
('MH02', N'Chuột không dây Logitech', 'NCC02', 'LH01', 200, N'Cái', 350000), 
('MH03', N'Máy in laser Canon 2900', 'NCC05', 'LH02', 30, N'Cái', 3800000), 
('MH04', N'Sữa tươi tiệt trùng Vinamilk', 'NCC04', 'LH03', 500, N'Thùng', 320000), 
('MH05', N'Bàn làm việc gỗ thông', 'NCC05', 'LH04', 40, N'Bộ', 1200000), 
('MH06', N'Giấy A4 Double A 70gsm', 'NCC06', 'LH08', 1000, N'Ram', 75000), 
('MH07', N'Tivi Sony Bravia 43 inch', 'NCC07', 'LH01', 25, N'Cái', 8500000), 
('MH08', N'Ống nhựa uPVC Bình Minh', 'NCC08', 'LH05', 300, N'Cây', 150000), 
('MH09', N'Áo sơ mi nam công sở', 'NCC09', 'LH07', 150, N'Cái', 250000), 
('MH10', N'Bút bi Thiên Long số 08', 'NCC06', 'LH08', 2000, N'Hộp', 35000); 
GO

-- 6. BẢNG DONDATHANG (Phụ thuộc KHACHHANG và NHANVIEN)--
INSERT INTO DONDATHANG (SOHOADON, MAKHACHHANG, MANHANVIEN, NGAYDATHANG, NGAYGIAOHANG, NGAYCHUYENHANG, NOIGIAOHANG)
VALUES 
('HD01', 'KH01', 'NV01', '2026-03-01', '2026-03-05', '2026-03-03', N'10 Nguyễn Văn Linh, Đà Nẵng'), 
('HD02', 'KH02', 'NV02', '2026-03-05', '2026-03-10', '2026-03-07', N'25 Phan Chu Trinh, Hà Nội'),
('HD03', 'KH03', 'NV03', '2026-03-10', '2026-03-15', '2026-03-12', N'50 Trường Chinh, TP.HCM'), 
('HD04', 'KH04', 'NV04', '2026-03-12', '2026-03-18', '2026-03-14', N'102 Tôn Thất Tùng, TP.HCM'), 
('HD05', 'KH05', 'NV05', '2026-03-15', '2026-03-20', '2026-03-17', N'45 Lê Duẩn, TP.HCM'), 
('HD06', 'KH06', 'NV06', '2026-03-20', '2026-03-25', '2026-03-22', N'89 Nguyễn Trãi, Hà Nội'), 
('HD07', 'KH07', 'NV07', '2026-03-22', '2026-03-28', '2026-03-24', N'190 Pasteur, TP.HCM'), 
('HD08', 'KH08', 'NV08', '2026-03-25', '2026-03-30', '2026-03-27', N'12 Đại lộ Bình Dương, Biên Hòa'), 
('HD09', 'KH09', 'NV09', '2026-03-28', '2026-04-02', '2026-03-30', N'33 Nam Kỳ Khởi Nghĩa, TP.HCM'), 
('HD10', 'KH10', 'NV10', '2026-04-01', '2026-04-06', '2026-04-03', N'77 Phan Đình Phùng, TP.HCM'); 
GO

-- 7. BẢNG CHITIETDATHANG (Phụ thuộc DONDATHANG và MATHANG)--

INSERT INTO CHITIETDATHANG (SOHOADON, MAHANG, GIABAN, SOLUONG, MUCGIAMGIA)
VALUES 
('HD01', 'MH01', 14500000, 2, 5.00), 
('HD01', 'MH02', 330000, 5, 0.00),  
('HD02', 'MH03', 3700000, 1, 2.00),--Thiết lập ràng buộc default cho số lượng là 1 (nên có thể tự nhập 1 hoặc sql tự truyền số lượng = 1)-- 
('HD03', 'MH04', 310000, 10, 5.00),  
('HD04', 'MH05', 1150000, 3, 10.00), 
('HD05', 'MH06', 72000, 20, 0.00),   
('HD06', 'MH07', 8200000, 1, 5.00),  
('HD07', 'MH08', 140000, 50, 2.50),  
('HD08', 'MH09', 240000, 10, 0.00),  
('HD09', 'MH10', 33000, 30, 0.00);   
GO
-- SỬ DỤNG DATABASE QuanLyDatHang ĐỂ SỬ DỤNG CÂU LỆNH UPDATE--
USE QuanLyDatHang;
GO
-- 1. Cập nhật lại giá trị trường NGAYCHUYENHANG của những bản ghi chưa xác định (NULL) bằng NGAYDATHANG--
UPDATE DONDATHANG
SET NGAYCHUYENHANG = NGAYDATHANG
WHERE NGAYCHUYENHANG IS NULL;
GO

-- 2. Tăng số lượng hàng của những mặt hàng do công ty [MTMILK] cung cấp lên gấp đôi--
UPDATE MATHANG
SET SOLUONG = SOLUONG * 2
WHERE MACONGTY IN (SELECT MACONGTY FROM NHACUNGCAP WHERE TENGIAODICH = 'MTMILK' OR TENCONGTY LIKE N'%MTMILK%');
GO

-- 3. Cập nhật NOIGIAOHANG bằng địa chỉ của khách hàng đối với những đơn hàng có NOIGIAOHANG chưa xác định (NULL)--
UPDATE D
SET D.NOIGIAOHANG = K.DIACHI
FROM DONDATHANG D
JOIN KHACHHANG K ON D.MAKHACHHANG = K.MAKHACHHANG
WHERE D.NOIGIAOHANG IS NULL;
GO

-- 4. Cập nhật dữ liệu trong bảng KHACHHANG sao cho nếu tên công ty và tên giao dịch trùng với nhà cung cấp thì địa chỉ, điện thoại, fax, e-mail phải giống nhau--
UPDATE K
SET K.DIACHI = N.DIACHI,
    K.DIENTHOAI = N.DIENTHOAI,
    K.FAX = N.FAX,
    K.EMAIL = N.EMAIL
FROM KHACHHANG K
JOIN NHACUNGCAP N ON K.TENCONGTY = N.TENCONGTY AND K.TENGIAODICH = N.TENGIAODICH;
GO

-- 5. Tăng lương lên gấp rưỡi (nhân 1.5) cho những nhân viên bán được tổng số lượng hàng nhiều hơn 100 trong năm 2022
UPDATE NHANVIEN
SET LUONGCOBAN = LUONGCOBAN * 1.5
WHERE MANHANVIEN IN (
    SELECT D.MANHANVIEN
    FROM DONDATHANG D
    JOIN CHITIETDATHANG CT ON D.SOHOADON = CT.SOHOADON
    WHERE YEAR(D.NGAYDATHANG) = 2022
    GROUP BY D.MANHANVIEN
    HAVING SUM(CT.SOLUONG) > 100
);
GO

-- 6. Tăng phụ cấp lên bằng 50% lương cho những nhân viên bán được hàng nhiều nhất
UPDATE NHANVIEN
SET PHUCAP = LUONGCOBAN * 0.5
WHERE MANHANVIEN IN (
    SELECT TOP 1 WITH TIES D.MANHANVIEN
    FROM DONDATHANG D
    JOIN CHITIETDATHANG CT ON D.SOHOADON = CT.SOHOADON
    GROUP BY D.MANHANVIEN
    ORDER BY SUM(CT.SOLUONG) DESC
);
GO

-- 8. Giảm 25% lương của những nhân viên trong năm 2023 không lập được bất kỳ đơn đặt hàng nào
UPDATE NHANVIEN
SET LUONGCOBAN = LUONGCOBAN * 0.75
WHERE MANHANVIEN NOT IN (
    SELECT DISTINCT MANHANVIEN 
    FROM DONDATHANG 
    WHERE YEAR(NGAYDATHANG) = 2023
);
GO
-- SỬ DỤNG DATABASE QuanLydatHang ĐỂ THỰC HIỆN CÂU LỆNH DELETE--


-- 1. Xoá khỏi bảng NHANVIEN những nhân viên đã làm việc trong công ty quá 40 năm (tính đến thời điểm hiện tại)
DELETE FROM NHANVIEN
WHERE DATEDIFF(YEAR, NGAYLAMVIEC, GETDATE()) > 40;
GO

-- 2. Xoá những đơn đặt hàng trước năm 2010 ra khỏi cơ sở dữ liệu (xóa chi tiết đơn hàng trước do vướng khóa ngoại nếu chưa bật Cascade)
DELETE FROM CHITIETDATHANG
WHERE SOHOADON IN (SELECT SOHOADON FROM DONDATHANG WHERE YEAR(NGAYDATHANG) < 2010);

DELETE FROM DONDATHANG
WHERE YEAR(NGAYDATHANG) < 2010;
GO

-- 3. Xoá khỏi bảng LOAIHANG những loại hàng hiện không có mặt hàng nào
DELETE FROM LOAIHANG
WHERE MALOAIHANG NOT IN (SELECT DISTINCT MALOAIHANG FROM MATHANG);
GO

-- 4. Xoá khỏi bảng KHACHHANG những khách hàng hiện không có bất kỳ đơn đặt hàng nào cho công ty
DELETE FROM KHACHHANG
WHERE MAKHACHHANG NOT IN (SELECT DISTINCT MAKHACHHANG FROM DONDATHANG);
GO

-- 5. Xoá khỏi bảng MATHANG những mặt hàng có số lượng bằng 0 và không được đặt mua trong bất kỳ đơn đặt hàng nào
DELETE FROM MATHANG
WHERE SOLUONG = 0 
  AND MAHANG NOT IN (SELECT DISTINCT MAHANG FROM CHITIETDATHANG);
GO
----------------------------------------------------------------BTTUAN8-----------------------------------------------------------------------------
------------------------------------a.Cho biết danh sách các đối tác cung cấp hàng cho công ty--------------------------------------------
SELECT *
FROM NHACUNGCAP;

-----------------------------------b. Mã hàng, tên hàng và số lượng của các mặt hàng hiện có trong công ty-------------------------------------------
SELECT MAHANG,TENHANG,SOLUONG
FROM MATHANG;

------------------------------------c. Họ tên và địa chỉ và năm bắt đầu làm việc của các nhân viên trong công ty--------------------------------------
SELECT *
FROM NHANVIEN;

SELECT HO,TEN,DIACHI,YEAR(NGAYLAMVIEC) AS NAMBATDAULAMVIEC
FROM NHANVIEN;

------------------------------------d.Địa chỉ và điện thoại của nhà cung cấp có tên giao dịch MTMILK là gì?-----------------------------------------
SELECT *
FROM NHACUNGCAP;

SELECT DIACHI,DIENTHOAI,TENGIAODICH
FROM NHACUNGCAP
WHERE TENGIAODICH = 'MTMILK';

------------------------------------e.Cho biết mã và tên của các mặt hàng có giá lớn hơn 100000 và số lượng hiện có ít hơn 50----------------------------

SELECT MAHANG,TENHANG,SOLUONG,FORMAT (GIAHANG,'C0','vn-VN') AS GIAHANG_FORMAT
FROM MATHANG
WHERE GIAHANG > 100000 AND SOLUONG < 50;

-------------------------------------f.Cho biết mỗi mặt hàng trong công ty do ai cấp---------------------------------------------------------------------
 SELECT *
 FROM MATHANG;
 SELECT MAHANG,TENHANG,MH.MACONGTY,TENCONGTY
 FROM MATHANG MH , NHACUNGCAP NCC
 WHERE MH.MACONGTY = NCC.MACONGTY;

 ------------------------------------g.Công ty Việt Tiến->(Cổ phần Công nghệ ABC) đã cung cấp những mặt hàng nào----------------------------------------

 SELECT NCC.MACONGTY,TENCONGTY, MAHANG,TENHANG
 FROM NHACUNGCAP NCC, MATHANG MH
 WHERE NCC.MACONGTY = MH.MACONGTY AND NCC.MACONGTY ='NCC02';

 ------------------------------------h.Loại hàng thực phẩm do những công ty nào cung cấp và địa chỉ của các công ty đó--------------------------------
 SELECT*
 FROM LOAIHANG;

 SELECT MH.MALOAIHANG,MAHANG,TENHANG,NCC.MACONGTY,TENCONGTY,DIACHI
 FROM LOAIHANG LH, NHACUNGCAP NCC, MATHANG MH
 WHERE MH.MALOAIHANG=LH.MALOAIHANG AND MH.MACONGTY= NCC.MACONGTY AND LH.TENLOAIHANG=N'Thực phẩm & Đồ uống';

 -----------------------------------i.Những khách hàng nào(tên giao dịch) đã đặt mua mặt hàng Sữa hộp XYZ của công ty----------------------------

 SELECT KH.MAKHACHHANG,KH.TENGIAODICH,MH.MAHANG,TENHANG,MH.MACONGTY,NCC.TENCONGTY,MH.TENHANG
 FROM KHACHHANG KH ,CHITIETDATHANG CTDH, NHACUNGCAP NCC,MATHANG MH,DONDATHANG DDH
 WHERE KH.MAKHACHHANG=DDH.MAKHACHHANG AND MH.MAHANG= CTDH.MAHANG AND MH.MACONGTY=NCC.MACONGTY AND MH.MALOAIHANG ='LH03' AND MH.TENHANG=N'Sữa hộp XYZ'


 ----------------------------------------------------------BTTUAN9----------------------------------------------------------------------------------------
 -------------------------j.Đơn đặt hàng số 1 do ai đặt và do nhân viên nào lập,thời gian và địa điểm giao hàng ở đâu-------------------------------------

 SELECT SOHOADON,DDH.MAKHACHHANG,KH.TENCONGTY,DDH.MANHANVIEN,NV.TEN,NGAYGIAOHANG,NOIGIAOHANG
 FROM DONDATHANG DDH,KHACHHANG KH,NHANVIEN NV
 WHERE DDH.MAKHACHHANG=KH.MAKHACHHANG AND DDH.MANHANVIEN=NV.MANHANVIEN AND SOHOADON='HD01';

 ------------------------k.Hãy cho biết số tiền lương mà công ty phải trả cho mỗi nhân viên là bao nhiêu(lương = lương cơ bản + phụ cấp)------------------
 SELECT MANHANVIEN,HO,TEN,LUONGCOBAN,PHUCAP, LUONGCOBAN+PHUCAP AS LUONG --vì đã thiết lập ràng buộc phụ cấp >=0 nên không cần dùng ISNULL
 FROM NHANVIEN;

 --l.TRong đơn đặt hàng số 3 đặt mua những mặt hàng nào và số tiền mà khách hàng phải trả(SOLUONG*GIABAN-SOLUONG*GIABAN*MUCGIAMGIA/100)cho mỗi mặt hàng là bao nhiêu

SELECT DDH.SOHOADON,CTDH.MAHANG,GIABAN,SOLUONG,MUCGIAMGIA,(SOLUONG*GIABAN-SOLUONG*GIABAN*MUCGIAMGIA/100) AS SOTIENTRA
FROM DONDATHANG DDH,CHITIETDATHANG CTDH
WHERE DDH.SOHOADON = CTDH.SOHOADON AND DDH.SOHOADON='HD03';

---m.Hãy cho biết những khách hàng nào lại chính là đối tác cung cấp hàng của công ty (tức là có cùng tên giao dịch)-------------------
SELECT*
FROM KHACHHANG;
SELECT*
FROM NHACUNGCAP;

SELECT KH.MAKHACHHANG,KH.TENCONGTY,KH.TENGIAODICH,MACONGTY
FROM NHACUNGCAP NCC, KHACHHANG KH
WHERE NCC.TENGIAODICH=KH.TENGIAODICH;

-----n.Trong công ty có những nhân viên nào cùng ngày sinh------------------------------------------------------------------------------------
SELECT MANHANVIEN,HO,TEN,NGAYSINH
FROM NHANVIEN 
WHERE NGAYSINH IN(SELECT NGAYSINH
                  FROM NHANVIEN
                  GROUP BY NGAYSINH
                  HAVING COUNT(*) > 1);

-----o.Những đơn đặt hàng nào yêu cầu giao hàng ngay tại công ty đặt hàng và những đơn đó là của công ty nào---------------------------------
SELECT DDH.SOHOADON, KH.TENCONGTY, DDH.NOIGIAOHANG, KH.DIACHI AS DIACHI_KHACHHANG
FROM DONDATHANG DDH,KHACHHANG KH
WHERE DDH.MAKHACHHANG = KH.MAKHACHHANG AND DDH.NOIGIAOHANG = KH.DIACHI;

----P.Cho biết tên công ty , tên giao dịch , địa chỉ và điện thoại của các khách hàng và các nhà cung cấp hàng cho công ty-----------------------------
SELECT TENCONGTY, TENGIAODICH, DIACHI, DIENTHOAI, N'Khách hàng' AS DOITAC FROM KHACHHANG
UNION
SELECT TENCONGTY, TENGIAODICH, DIACHI, DIENTHOAI, N'Nhà cung cấp' AS DOITAC FROM NHACUNGCAP;

------------------------------------q. Những mặt hàng nào chưa từng được khách hàng đặt mua?--------------------------------------------------------------
SELECT MAHANG, TENHANG
FROM MATHANG
WHERE MAHANG NOT IN (SELECT DISTINCT MAHANG FROM CHITIETDATHANG);

---------------------r. Những nhân viên nào của công ty chưa từng lập bất kỳ một hoá đơn đặt hàng nào?----------------------------------------
SELECT MANHANVIEN, HO, TEN
FROM NHANVIEN
WHERE MANHANVIEN NOT IN (SELECT DISTINCT MANHANVIEN FROM DONDATHANG);



----------------------------------------------------------BTTUAN10--------------------------------------------------------------------------------------
---s)	Những nhân viên nào của công ty có lương cơ bản cao nhất?
SELECT *
FROM NHANVIEN
WHERE LUONGCOBAN = (SELECT MAX(LUONGCOBAN)
                    FROM NHANVIEN);

----t)	Tổng số tiền mà khách hàng phải trả cho mỗi đơn đặt hàng là bao nhiêu? 
SELECT SOHOADON,SUM(GIABAN*(1 -MUCGIAMGIA/100)*SOLUONG) AS TONGTIEN
FROM CHITIETDATHANG
GROUP BY SOHOADON;

----u)	Trong năm 2003, những mặt hàng nào chỉ được đặt mua đúng một lần.
SELECT CT.MAHANG,TENHANG
FROM DONDATHANG DDH, CHITIETDATHANG CT, MATHANG MH
WHERE DDH.SOHOADON = CT.SOHOADON AND CT.MAHANG = MH.MAHANG
        AND YEAR(NGAYDATHANG) = '2003'
GROUP BY CT.MAHANG,TENHANG
HAVING COUNT(DISTINCT DDH.SOHOADON) = 1;

---v)	Hãy cho biết mỗi một khách hàng đã phải bỏ ra bao nhiêu tiền để đặt mua hàng của công ty?
SELECT DISTINCT DDH.MAKHACHHANG ,TENCONGTY,SUM(GIABAN*(1 -MUCGIAMGIA/100)*SOLUONG) AS TONGTIENPHAITRA
FROM KHACHHANG KH,DONDATHANG DDH,CHITIETDATHANG CT
WHERE DDH.MAKHACHHANG=KH.MAKHACHHANG AND DDH.SOHOADON=CT.SOHOADON 
GROUP BY DDH.MAKHACHHANG,TENCONGTY;

---w)	Mỗi một nhân viên của công ty đã lập bao nhiêu đơn đặt hàng (nếu nhân viên chưa hề lập một hoá đơn nào thì cho kết quả là 0)
SELECT DDH.MANHANVIEN,HO,TEN,COUNT(SOHOADON) AS SODONHANG
FROM DONDATHANG DDH,NHANVIEN NV
WHERE DDH.MANHANVIEN = NV.MANHANVIEN
GROUP BY DDH.MANHANVIEN,HO,TEN;

---x)	Cho biết tổng số tiền hàng mà cửa hàng thu được trong mỗi tháng của năm 2003 (thời được gian tính theo ngày đặt hàng). 
SELECT MONTH(NGAYDATHANG) AS THANG , SUM(SOLUONG*GIABAN*(1-MUCGIAMGIA/100)) AS DOANHTHU
FROM DONDATHANG DDH , CHITIETDATHANG CT
WHERE DDH.SOHOADON = CT.SOHOADON AND YEAR(NGAYDATHANG) = '2003'
GROUP BY MONTH(NGAYDATHANG);

---y)	Hãy cho biết tổng số tiền lời mà công ty thu  được từ mỗi mặt hàng trong năm 2003. 
SELECT  SUM(SOLUONG*GIABAN*(1-MUCGIAMGIA/100)) AS DOANHTHU
FROM DONDATHANG DDH , CHITIETDATHANG CT
WHERE DDH.SOHOADON = CT.SOHOADON AND YEAR(NGAYDATHANG) = '2003'

---z)	Hãy cho biết tổng số lượng hàng của mỗi mặt hàng mà công ty đã có (tổng số lượng hàng hiện có và đã bán).
SELECT MH.MAHANG, TENHANG,  MH.SOLUONG + SUM(CT.SOLUONG) AS TONGSOLUONGHANG
FROM MATHANG MH
LEFT JOIN CHITIETDATHANG CT ON MH.MAHANG = CT.MAHANG
GROUP BY MH.MAHANG, MH.TENHANG, MH.SOLUONG;

---------------------------------------------------BTTUAN 11-----------------------------------------------------------------------------
--BÀI 1.	Tạo thủ tục lưu trữ để thông qua thủ tục này có thể bổ sung thêm một bản ghi mới cho bảng MATHANG 
--(thủ tục phải thực hiện kiểm tra tính hợp lệ của dữ liệu cần bổ sung: không trùng khoá chính và đảm bảo toàn vẹn tham chiếu) 

CREATE PROCEDURE pr_ThemMatHang
    @MAHANG CHAR(10),
    @TENHANG NVARCHAR(100),
    @MACONGTY CHAR(10),
    @MALOAIHANG CHAR(10),
    @SOLUONG DECIMAL(10,2),
    @DONVITINH NVARCHAR(30),
    @GIAHANG DECIMAL(18,2)
AS
BEGIN
    --Kiểm tra trùng khóa chính
    IF EXISTS (SELECT 1 
               FROM MATHANG 
               WHERE MAHANG = @MAHANG)
    BEGIN
        RAISERROR (N'Lỗi: Mã mặt hàng đã tồn tại trong hệ thống!', 16, 1);
        RETURN;
    END

    --Kiểm tra tính toàn vẹn tham chiếu với bảng NHACUNGCAP
    IF NOT EXISTS (SELECT 1 
                   FROM NHACUNGCAP 
                   WHERE MACONGTY = @MACONGTY)
    BEGIN
        RAISERROR (N'Lỗi: Mã công ty cung cấp không tồn tại!', 16, 1);
        RETURN;
    END

    --Kiểm tra tính toàn vẹn tham chiếu với bảng LOAIHANG
    IF NOT EXISTS (SELECT 1 
                   FROM LOAIHANG 
                   WHERE MALOAIHANG = @MALOAIHANG)
    BEGIN
        RAISERROR (N'Lỗi: Mã loại hàng không tồn tại!', 16, 1);
        RETURN;
    END

    --Nếu thỏa mãn tất cả điều kiện thì chèn dữ liệu
    INSERT INTO MATHANG (MAHANG, TENHANG, MACONGTY, MALOAIHANG, SOLUONG, DONVITINH, GIAHANG)
    VALUES (@MAHANG, @TENHANG, @MACONGTY, @MALOAIHANG, @SOLUONG, @DONVITINH, @GIAHANG);
    PRINT N'Thêm mới mặt hàng thành công!';
END
--SỬ DỤNG--
    --1. Thêm mặt hàng có mã mới và thông tin hợp lệ.
SELECT*
FROM MATHANG;
SELECT*
FROM LOAIHANG;
EXEC pr_ThemMatHang 
                    @MAHANG='MH11',
                    @TENHANG=N'Quần tây công sở',
                    @MACONGTY='NCC09',
                    @MALOAIHANG='LH07',
                    @SOLUONG='2000',
                    @DONVITINH=N'Cái',
                    @GIAHANG='350000';

    --2. Thêm mặt hàng có mã đã tồn tại.
EXEC pr_ThemMatHang @MAHANG='MH10',
                    @TENHANG=N'Quần Jeans',
                    @MACONGTY='NCC09',
                    @MALOAIHANG='LH07',
                    @SOLUONG='2000',
                    @DONVITINH=N'Cái',
                    @GIAHANG='360000';

    --3. Thêm mặt hàng với mã nhà cung cấp không tồn tại.
    SELECT*
    FROM NHACUNGCAP;
    EXEC pr_ThemMatHang @MAHANG='MH12',
                        @TENHANG=N'Quần Jeans',
                        @MACONGTY='NCC11',
                        @MALOAIHANG='LH07',
                        @SOLUONG='2000',
                        @DONVITINH=N'Cái',
                        @GIAHANG='360000';

    --4. Thêm mặt hàng với mã loại hàng không tồn tại.
    SELECT*
    FROM LOAIHANG;
    EXEC pr_ThemMatHang @MAHANG='MH13',
                        @TENHANG=N'Áo khoác lông',
                        @MACONGTY='NCC09',
                        @MALOAIHANG='LH09',
                        @SOLUONG='2000',
                        @DONVITINH=N'Cái',
                        @GIAHANG='400000';




--BÀI 2.	Tạo thủ tục lưu trữ có chức năng thống kê tổng số lượng hàng bán được của một mặt hàng có mã bất kỳ 
--(mã mặt hàng cần thống kê là tham số của thủ tục). 
SELECT*
FROM[dbo].[DONDATHANG];
SELECT*
FROM [dbo].[CHITIETDATHANG]

CREATE PROCEDURE pr_ThongKeSoLuong
                @MAHANG CHAR(20)
AS
BEGIN
    SELECT MH.MAHANG,TENHANG,ISNULL(SUM(CT.SOLUONG),0 ) AS TONG_SOLUONGBANRA
    FROM MATHANG MH
    LEFT JOIN CHITIETDATHANG CT
    ON MH.MAHANG = CT.MAHANG
    WHERE MH.MAHANG = @MAHANG
    GROUP BY MH.MAHANG,TENHANG
END
--SỬ DỤNG (Chú ý là nếu mặt hàng chưa được bán, thủ tục vẫn trả về một dòng có tổng số lượng bằng 0).
SELECT*
FROM [dbo].[CHITIETDATHANG]
EXEC pr_ThongKeSoLuong @MAHANG='MH01'
EXEC pr_ThongKeSoLuong @MAHANG='MH11'



--BÀI 3.	Viết hàm trả về một bảng trong đó cho biết tổng số lượng hàng bán được của mỗi mặt hàng. 
--Sử dụng hàm này để thống kê xem tổng số lượng hàng (hiện có và đã bán) của mỗi mặt hàng là bao nhiêu.
CREATE FUNCTION fn_TongSoLuongHangBanDuoc() 
RETURNS TABLE
AS
RETURN
(
    SELECT MH.MAHANG, MH.TENHANG, ISNULL(SUM(CT.SOLUONG), 0) AS TongSoLuongBan
    FROM MATHANG MH
    LEFT JOIN CHITIETDATHANG CT ON MH.MAHANG = CT.MAHANG
    GROUP BY MH.MAHANG, MH.TENHANG
);
--SỬ DỤNG
SELECT MH.MAHANG, 
       MH.TENHANG, 
       MH.SOLUONG AS SoLuong_HienCo, 
       F.TongSoLuongBan AS SoLuong_DaBan, 
       (MH.SOLUONG + F.TongSoLuongBan) AS TongSoLuong
FROM MATHANG MH
JOIN fn_TongSoLuongHangBanDuoc() F 
ON MH.MAHANG = F.MAHANG;


---------------------------------------------------BTTUAN 12,13---------------------------------------------------------------------------------------
--1.VIẾT TRIGGER CHO BẢNG CHITIETDATHANG THỰC HIỆN CÁC YÊU CẦU SAU: 
    --Khi thêm mới (INSERT) một chi tiết đặt hàng:
CREATE TRIGGER tgCTDH_Insert
ON CHITIETDATHANG
AFTER INSERT  
AS
BEGIN
 --Nếu số lượng tồn kho lớn hơn hoặc bằng số lượng bán ra → cho phép thêm dữ liệu và tự động giảm số lượng hàng tồn kho. 
 --Ngược lại → hủy bỏ thao tác thêm dữ liệu. 
 IF EXISTS (SELECT *
            FROM Inserted I
            JOIN MATHANG MH ON I.MAHANG = MH.MAHANG
            WHERE MH.SOLUONG < I.SOLUONG) 
            BEGIN
                PRINT (N'SỐ LƯỢNG HÀNG TRONG KHO KHÔNG ĐỦ');
                ROLLBACK TRANSACTION;
            END
            UPDATE MH
            SET MH.SOLUONG = MH.SOLUONG - I.SOLUONG
            FROM MATHANG MH
            JOIN Inserted I ON MH.MAHANG = I.MAHANG
END

--SỬ DỤNG
SELECT*
FROM CHITIETDATHANG

SELECT*
FROM MATHANG


    --Khi cập nhật (UPDATE) số lượng hàng bán: 
CREATE TRIGGER tgCTDH_Update
ON CHITIETDATHANG
AFTER UPDATE
AS
BEGIN
    --Kiểm tra số lượng bán phải lớn hơn hoặc bằng 1 và không được vượt quá số lượng hàng tồn kho có thể bán. 
    --Nếu dữ liệu hợp lệ → tự động điều chỉnh lại số lượng hàng tồn kho (tăng hoặc giảm tương ứng với số lượng thay đổi). 
    --Ngược lại → hủy bỏ thao tác cập nhật.  
    IF EXISTS (SELECT*
               FROM INSERTED I
               JOIN DELETED D ON I.SOHOADON = D.SOHOADON AND I.MAHANG = D.MAHANG
               JOIN MATHANG MH ON D.MAHANG = MH.MAHANG
               WHERE I.SOLUONG < 1 OR (I.SOLUONG - D.SOLUONG ) > MH.SOLUONG
               )
    BEGIN
        RAISERROR (N'LỖI: SỐ LƯỢNG BÁN PHẢI LỚN HƠN HOẶC BẰNG 1 VÀ KHÔNG VƯỢT QUÁ SỐ LUỌNG TỒN KHO',16,1);
        ROLLBACK TRANSACTION;
        RETURN;
    END
    UPDATE MATHANG
    SET SOLUONG = MH.SOLUONG - (I.SOLUONG - D.SOLUONG)
    FROM MATHANG MH
    JOIN INSERTED I ON MH.MAHANG = I.MAHANG 
    JOIN DELETED D ON I.SOHOADON = D.SOHOADON AND I.SOHOADON = D.SOHOADON
END

SELECT*
FROM CHITIETDATHANG
SELECT*
FROM MATHANG
--SỐ LƯỢNG KHO ĐÁP ỨNG ĐỦ SỐ LƯỢNG ĐẶT
UPDATE CHITIETDATHANG
SET SOLUONG ='25'
WHERE SOHOADON='HD06' AND MAHANG = 'MH07'
--SỐ LƯỢNG KHO KHÔNG ĐÁP ỨNG ĐỦ SỐ LƯỢNG ĐẶT
UPDATE CHITIETDATHANG
SET SOLUONG ='27'
WHERE SOHOADON='HD06' AND MAHANG = 'MH07'

    --Khi xóa (DELETE) một chi tiết đặt hàng: 
CREATE TRIGGER tgCTDH_Delete
ON CHITIETDATHANG
AFTER DELETE
AS
BEGIN
    --Tự động cộng trả số lượng hàng đã bán vào số lượng tồn kho trong bảng MATHANG. 
    --Đảm bảo số lượng hàng tồn kho được cập nhật chính xác sau khi xóa chi tiết đặt hàng.
    UPDATE MATHANG
    SET SOLUONG = MH.SOLUONG + D.SOLUONG
    FROM MATHANG MH
    JOIN DELETED D ON MH.MAHANG = D.MAHANG 
END

SELECT*
FROM MATHANG

SELECT*
FROM CHITIETDATHANG
--XÓA BẢNG CHITIETDATHANG DÒNG CÓ MÃ HÓA ĐƠN VÀ MÃ HÀNG LÀ HD02,MH03 CÓ SỐ LƯỢNG LÀ 1
--> SỐ LƯỢNG BAN ĐẦU CỦA BẢNG MẶT HÀNG LÀ 30-- SAU KHI CỘNG TRẢ LÀ 31
DELETE FROM CHITIETDATHANG
WHERE SOHOADON = 'HD02' AND MAHANG='MH03'

--2. Viết trigger cho bảng CHITIETDATHANG 
CREATE TRIGGER tgCTDH_Insert2
ON CHITIETDATHANG
AFTER INSERT
AS
BEGIN
    --chỉ chấp nhận giá hàng bán ra phải nhỏ hơn hoặc bằng giá gốc (giá của mặt hàng trong bảng MATHANG).
    IF EXISTS (SELECT*
               FROM INSERTED I
               JOIN MATHANG MH ON I.MAHANG = MH.MAHANG
               WHERE I.GIABAN > MH.GIAHANG)
    BEGIN
       RAISERROR (N'LỖI: GIÁ BÁN PHẢI NHỎ HƠN HOẶC BẰNG GIÁ GỐC',16,1);
       ROLLBACK TRANSACTION;
       RETURN;
    END
END


SELECT*
FROM MATHANG

SELECT*
FROM CHITIETDATHANG
--GIÁ GỐC 350.000 VÀ SAU KHI TRIGGER KIỂM TRA BÁO LỖI
INSERT INTO CHITIETDATHANG 
VALUES ('HD10','MH11',400000,1,0)


--3. Viết một TRANSACTION thực hiện thêm mới một đơn đặt hàng gồm: 
    --Thêm dữ liệu vào bảng DONDATHANG. 
    --Thêm một hoặc nhiều dòng dữ liệu vào bảng CHITIETDATHANG. 
BEGIN TRY
    BEGIN TRANSACTION;
    INSERT INTO DONDATHANG
    VALUES ('HD11','KH10','NV01','2026-06-10','2026-6-13','2026-6-11',N'66 Cao Thắng, Đà Nẵng')

    INSERT INTO CHITIETDATHANG
    VALUES
        ('HD11', 'MH01', 14800000, 1, 0.00),  
        ('HD11', 'MH02', 340000,   2, 0.00);
    COMMIT TRANSACTION;
    PRINT N'Thêm đơn đặt hàng thành công';
END TRY
BEGIN CATCH
    ROLLBACK TRANSACTION;
    PRINT N'Thêm đơn đặt hàng thất bại'
END CATCH

SELECT*
FROM DONDATHANG

SELECT*
FROM KHACHHANG
