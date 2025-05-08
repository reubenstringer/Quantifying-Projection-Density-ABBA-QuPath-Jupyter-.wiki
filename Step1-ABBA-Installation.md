# Step 1: Install ABBA & QuPath and Align Coronal Slices

For a detailed explanation of ABBA & QuPath installation and coronal section alignment, see:

1. [ABBA Documentation](https://abba-documentation.readthedocs.io/en/latest/index.html)  
2. [Video Walkthrough](https://youtu.be/sERGONVw4zE?si=S3gpdLsiP-iBIb7O)  

---

**Briefly:**

---

## ABBA Installation Methods

### 1. Windows Installer
- Download the ABBA standalone installer for Windows  
- Run it — GUI, CLI, DeepSlice & BrainGlobe support all pre-configured  

---

### 2. Fiji Plugin Manager
1. **Install Fiji** from https://fiji.sc  
2. **Enable ABBA**  
   - Help → Update… → Manage update sites  
   - Check **PTBIOP** (and **OMERO** if needed) → Apply → Restart Fiji  
3. **Install & configure elastix**  
   - Download **elastix 5.2.0** and extract  
   - (Windows) Install Visual C++ redistributable  
   - (macOS) Allow executables in Security & Privacy  
4. **Test in Fiji**  
   - Plugins → BIOP → Elastix → Test elastix  
   - Point to `elastix` & `transformix` executables → Run test  
5. **(Optional) DeepSlice Local**  
   - Create a conda env for `deepslice`  
   - Configure that env in Fiji  

---

### 3. Python Environment
- Create/activate a conda or venv environment  
- `pip install abba-python brainglobe-atlasapi deepslice`  
- Launch Fiji using that environment (e.g. `bash -lc 'ImageJ-linux64 --run'`)  

---

## QuPath Extension

1. Download `qupath-extension-abba-*.zip`  
2. Unzip and **drag & drop** the `.jar` files into QuPath’s main window  
3. Restart QuPath  
4. Verify under **Extensions → Manage extensions**  

---


 



