# 🔨 Build from Source

Developer guide to build MUFUS yourself.

---

## 📋 Prerequisites

### Required Software:

- **Visual Studio 2022** (Community or higher)
- **.NET Framework 4.8 SDK**
- **Git** for Windows
- **Windows 10/11** (64-bit)

---

## 📥 Download & Setup

### Step 1: Install Visual Studio 2022

**Download:**
- https://visualstudio.microsoft.com/downloads/

**During installation, select:**
- ✅ .NET desktop development
- ✅ Windows Forms & WPF

---

### Step 2: Clone Repository

**Using Git Bash:**

```bash
git clone https://github.com/myselfmk061/MUFUS.git
cd MUFUS

Or download ZIP:


GitHub → Code → Download ZIP
Extract to folder
🔧 Building the Project
Step 1: Open Solution


1. Navigate to project folder
2. Double-click MUFUS.sln
3. Visual Studio will open
Step 2: Restore NuGet Packages


1. Tools → NuGet Package Manager
2. Package Manager Console
3. Wait for packages to restore

Or:


Solution Explorer → Right-click Solution
→ Restore NuGet Packages
Step 3: Build
Debug Build:


Build → Build Solution
(or Ctrl + Shift + B)


Release Build:

1. Top toolbar → Change "Debug" to "Release"
2. Build → Rebuild Solution
Step 4: Run
From Visual Studio:

Debug → Start Debugging (F5)

⚠️ Must run as Administrator!
From Explorer:

Navigate to:
bin\Debug\MUFUS.exe (Debug build)
bin\Release\MUFUS.exe (Release build)

Right-click → Run as administrator