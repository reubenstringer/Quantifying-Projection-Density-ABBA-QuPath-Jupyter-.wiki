# Step 1: Install ABBA & QuPath and Align Coronal Slices

For a detailed explanation of ABBA & QuPath installation and coronal section alignment, see:

1. [ABBA Documentation](https://abba-documentation.readthedocs.io/en/latest/index.html)  
2. [Video Walkthrough](https://youtu.be/sERGONVw4zE?si=S3gpdLsiP-iBIb7O)  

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


 ## Step X: Creating a Compatible QuPath Project

> **Warning:** Do not modify the images in the project once they have been opened and used in ABBA. Changing the images may cause ABBA to function improperly.

> **Hint:** Using a QuPath project is the preferred method for working with ABBA, as it greatly simplifies downstream processing.

---

### Dataset Requirements

- ABBA expects a set of brain slices from a **single animal**.  
  - For multiple animals, create a separate QuPath project per animal.  
  - Combining animals in one project reduces flexibility for setting individual cutting angles.

---

### Supported Image Formats

- Any format supported by Bio-Formats  
- Data streamed from an OMERO server  
- XML-defined BigDataViewer datasets  
- A QuPath project (uses Bio-Formats and OMERO under the hood)  

> **Note:** Review pyramidal file format requirements to ensure compatibility.

---

### Setting Up a QuPath Project

1. **Create a new project**  
   - Drag an empty folder into QuPath’s main window.  
2. **Import your images**  
   - Drag & drop `.tif` or other supported files into the project.  
3. **Use Bio-Formats builder**  
   - When prompted, select **Bio-Formats** and click **Import**.

> **Note:**  
> - To work with OMERO images, install the **OMERO-RAW** extension:  
>   `Extensions → OMERO-RAW → Browse server…`  
> - Import directly from your OMERO server as needed.

---

> **Warning:**  
> Ensure all images are correctly calibrated (e.g., microns or millimeters).  
> In QuPath’s **Image** tab, verify the physical unit. If it’s set to pixels, adjust the pixel size **before** running ABBA, or images will be scaled incorrectly.

---

> **Tip:**  
> Once imported, you can leave QuPath open and proceed with the rest of the ABBA workflow.

---

> **Tip:**  
> For containerized deployments, consider using minimal images (e.g., Minimus) to reduce attack surface.  




