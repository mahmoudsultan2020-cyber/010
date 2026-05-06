# Installation & Setup Guide

## 🔧 Step-by-Step Installation

### Prerequisites
- Adobe Illustrator CS6 or newer
- macOS or Windows
- Administrator access to Illustrator folder

---

## 📍 Installation Paths

### **Adobe Illustrator CC 2025 (macOS)**
```
~/Library/Application Support/Adobe/Adobe Illustrator CC 2025/en_US/Presets/Scripts/
```

### **Adobe Illustrator CC 2026 (macOS)**
```
~/Library/Application Support/Adobe/Adobe Illustrator CC 2026/en_US/Presets/Scripts/
```

### **Adobe Illustrator CC (Windows)**
```
C:\Program Files\Adobe\Adobe Illustrator CC 2025\Presets\Scripts\
```

### **Adobe Illustrator 2026 (Windows)**
```
C:\Program Files\Adobe\Adobe Illustrator 2026\Presets\Scripts\
```

### **Creative Cloud Shared (All Versions)**
```
/Applications/Adobe Illustrator CC/Presets/Scripts/
```

---

## 📥 Installation Steps

### **Method 1: Direct Download**

1. Download `MahmoudSultan_BrandingEngine.jsx`
2. Navigate to Scripts folder (see paths above)
3. Place file in Scripts folder
4. Restart Illustrator
5. Access via: `File > Scripts > MahmoudSultan_BrandingEngine`

### **Method 2: Via Repository Clone**

```bash
# Clone repository
git clone https://github.com/mahmoudsultan2020-cyber/010.git

# Copy script to Illustrator folder (macOS)
cp 010/MahmoudSultan_BrandingEngine.jsx \
   ~/Library/Application\ Support/Adobe/Adobe\ Illustrator\ CC\ 2026/en_US/Presets/Scripts/

# Copy script to Illustrator folder (Windows)
copy "010\MahmoudSultan_BrandingEngine.jsx" ^
     "C:\Program Files\Adobe\Adobe Illustrator 2026\Presets\Scripts\"
```

### **Method 3: Use Other Script Menu**

If you can't locate the scripts folder:
1. Open Illustrator
2. Go to `File > Scripts > Other Script...`
3. Browse to your downloaded `MahmoudSultan_BrandingEngine.jsx`
4. Click Open

---

## ✅ Verify Installation

1. **Restart Illustrator**
2. Navigate to `File > Scripts`
3. You should see `MahmoudSultan_BrandingEngine` in the list
4. If not visible:
   - Check file extension is `.jsx`
   - Verify placement in correct Scripts folder
   - Restart Illustrator again

---

## 🚀 First Run

### **Quick Start**

1. Create new Illustrator document
2. Import or create a vector logo
3. Select the logo
4. Run: `File > Scripts > MahmoudSultan_BrandingEngine`
5. Dialog appears - configure options
6. Click [Create]
7. 16 artboards generate automatically

### **Sample Test Logo**

If you don't have a logo:
1. Create simple shapes (circles, rectangles)
2. Apply different colors (red, blue, green)
3. Group them together
4. Select group and run script

---

## 🔄 Updating the Script

### **Manual Update**

1. Download latest `MahmoudSultan_BrandingEngine.jsx`
2. Replace old file in Scripts folder
3. Restart Illustrator
4. Test with small file

### **Git Update**

```bash
cd 010
git pull origin main
cp MahmoudSultan_BrandingEngine.jsx ~/Scripts/Illustrator/
```

---

## 🆘 Troubleshooting

### **Script not in menu**

**Check 1: File Location**
```bash
# macOS - verify file exists
ls ~/Library/Application\ Support/Adobe/Adobe\ Illustrator\ CC\ 2026/en_US/Presets/Scripts/ | grep Mahmoud

# Windows - verify file exists
dir "C:\Program Files\Adobe\Adobe Illustrator 2026\Presets\Scripts\" | findstr Mahmoud
```

**Check 2: File Extension**
- Ensure filename ends with `.jsx`
- NOT `.jsx.txt` or `.js`

**Check 3: Permissions**
```bash
# macOS - add execute permission
chmod +x ~/Library/Application\ Support/Adobe/Adobe\ Illustrator\ CC\ 2026/en_US/Presets/Scripts/MahmoudSultan_BrandingEngine.jsx
```

**Check 4: Restart**
- Close Illustrator completely
- Reopen Illustrator
- Check Scripts menu again

---

### **Error: "No document open"**

**Solution:**
1. Create new Illustrator document
2. Import a logo or create shapes
3. Run script again

---

### **Error: "Please select a vector logo"**

**Solution:**
1. Click on the logo in the artboard
2. Ensure selection is highlighted
3. Use Ctrl+A (Cmd+A) if needed
4. Run script

---

### **Error: "ExtendScript Error"**

**Solution:**
1. Check Illustrator version (CS6+)
2. Update Illustrator to latest version
3. Try saving document first
4. Restart Illustrator
5. Try again

---

## 📦 System Requirements

| Requirement | Minimum | Recommended |
|------------|---------|-------------|
| Illustrator | CS6 | CC 2025+ |
| RAM | 2 GB | 8 GB |
| Disk Space | 50 MB | 500 MB |
| Processor | Intel/AMD Dual Core | Quad Core+ |
| OS | OS X 10.9+ / Win 7+ | macOS 10.15+ / Win 10+ |

---

## 🌐 Compatibility Matrix

| Version | macOS | Windows | Status |
|---------|-------|---------|--------|
| CS6 | ✅ | ✅ | Supported |
| CC 2015 | ✅ | ✅ | Supported |
| CC 2017 | ✅ | ✅ | Supported |
| CC 2019 | ✅ | ✅ | Supported |
| CC 2020 | ✅ | ✅ | Supported |
| CC 2021 | ✅ | ✅ | Supported |
| CC 2022 | ✅ | ✅ | Supported |
| CC 2023 | ✅ | ✅ | Supported |
| CC 2024 | ✅ | ✅ | Supported |
| CC 2025 | ✅ | ✅ | Tested |
| CC 2026 | ✅ | ✅ | Tested |

---

## 🔐 Security Notes

- Script only reads logo properties
- No data is sent externally
- All processing is local
- No internet required
- Safe to use with proprietary logos

---

## 📞 Need Help?

If you encounter issues:

1. **Check README.md** - Full documentation
2. **Review INSTALLATION.md** - This guide
3. **Check Illustrator console** - `Window > Type > Errors`
4. **Contact Support**: 00201098772552

---

*Last Updated: 2026-05-06*
