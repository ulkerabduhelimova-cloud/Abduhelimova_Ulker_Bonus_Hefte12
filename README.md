# Tələbə Siyahısı İdxalçısı (Bonus Tapşırıq - Mövzu 12)

Bu layihə **Windows Forms (.NET Framework 4.8, C# 7.3)** üzərində qurulub və `students.json` faylından tələbə siyahısını `using (var reader = new StreamReader(...))` bloku ilə oxuyaraq düzgün elementləri cədvəldə (`DataGridView`), xətalı elementləri isə `ListBox`-da göstərir.

## Ekran görüntüləri

### Uğurlu yükləmə
![Uğurlu yükləmə](screenshots/success.png)

### Fayl olmayan hal
![Fayl olmayan hal](screenshots/missing-file.png)

## Visual Studio-da işə salmaq
1. `StudentListImporter.sln` faylını Visual Studio-da açın.
2. **Solution Explorer**-də solution üzərinə sağ klik edib **Restore NuGet Packages** seçin (`Newtonsoft.Json` 13.0.3).
3. **F5** (Start) düyməsinə basaraq proqramı işə salın və **"Faylı yüklə"** düyməsini klikləyin.

## Gözlənilən nəticə
- **Düzgün tələbələr (3):** Aysel Həsənova (19), Rəşad Məmmədov (20), Elçin Quliyev (17)
- **Xətalı elementlər (4):**
  - Element 3: Yaş ədəd deyil (`abc`)
  - Element 5: Yaş 16-60 aralığında olmalıdır (`200`)
  - Element 6: E-poçt artıq var (`rashad@mail.com`)
  - Element 7: E-poçt boşdur
