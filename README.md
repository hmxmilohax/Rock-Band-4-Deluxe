<div align="center">

![Header Image](dependencies/header.png)

# Downloads and install instructions have been moved to our [website](https://rb4dx.milohax.org/)!

<br/> <br/>

# Welcome to the *Rock Band 4 Deluxe* repository!

### Below are instructions for building the game yourself.<br/>[Please visit our website if you're looking for downloads](https://rb4dx.milohax.org/).

<br/> <br/>

# 📥 [Downloads](https://rb4dx.milohax.org/)

</div>
<br/> <br/>

# 🔨 Building (NOT standard download and install)

## NOTE: This is for *building the game*, for developers and contributors. <br/> If you're looking for downloads, [please visit our website](https://rb4dx.milohax.org/).

### Installing Python (Required)

* Head to the [**Python downloads**](https://www.python.org/downloads/), download and install Python (version 3.9 or later).
  * ***Select "Add python.exe to PATH"*** on the installer.

![Python PATH](dependencies/images/pythonpath.png)

### Initializing the Repo

* Go to the **[Releases](https://github.com/hmxmilohax/rock-band-4-deluxe/releases)** of this repo and **download `_init_repo.py`**.
  * Make a new **empty** folder, **put `_init_repo.py` in the folder, and run it**. This will pull the repo down for you and make sure you're completely up to date. **This will take some time.**

### ***The folder should look like this once it's done:***

![Repo Folder](dependencies/images/repofolder.png)

### ✅ ***The Rock Band 4 Deluxe repo is now set up!***

From here, you can make any personal modifications to the game or build it yourself.

  * Run the `build.bat` script to build *Rock Band 4 Deluxe*.
  * Built contents will be in the `_build` folder on the root of the repo.

You can now return to [**Installing**](#-installing)

# 🖥️ Dependencies

[Git for Windows](https://gitforwindows.org/) - CLI application to allow auto updating Deluxe repo files

[Python](https://www.python.org/downloads/) - For user script functionality (NOTE: 3.9 or newer is highly recommended!)

[LibForge](https://github.com/mtolly/LibForge) - ForgeTool ([fork](https://github.com/LlysiX/LibForge/tree/rb4dx-png2tex-bitmap)) for modifying Rock Band 4 Textures

[DtxCS](https://github.com/InvoxiPlayGames/DtxCS) - For serializing Rock Band dtb files

[forgecsv](https://github.com/InvoxiPlayGames/forgecsv) - For serializing Rock Band 4 Locale CSV files

[RB4DX-Plugin](https://github.com/LlysiX/RB4DX-Plugin) - GoldHEN Plugin used for loading RB4DX flies
