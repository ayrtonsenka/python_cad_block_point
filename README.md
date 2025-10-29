# AutoCAD – Blok u tačke i preseci

Python alat za rad sa AutoCAD crtežima koji omogućava:
- pronalaženje preseka linija (izohipse),
- pretvaranje blokova u tačke,
- i izvoz koordinata i visina u Excel.

Alat koristi AutoCAD API (preko `pyautocad` i `win32com.client`) i pruža jednostavan Tkinter interfejs za unos i izbor opcija.

---

## Funkcionalnosti

- Detekcija preseka između osnovne linije i linija iz odabranog layera  
- Interpolacija Z-koordinata (visina) na presečnim tačkama  
- Pretvaranje AutoCAD blokova u tačke sa koordinatama  
- Filtriranje tačaka u zoni definisanog offseta oko polilinije  
- Izvoz rezultata (Station, Elevation) u Excel fajl  
- Jednostavan Tkinter GUI za izbor režima rada i parametara  

---

## Korišćene biblioteke

- `pyautocad`  
- `win32com.client`  
- `pythoncom`  
- `tkinter`  
- `numpy`  
- `pandas`  
- `openpyxl`  
- `Pillow`  
- `ezdxf`

Instalacija potrebnih paketa:

```bash
pip install pyautocad pywin32 numpy pandas openpyxl Pillow ezdxf
