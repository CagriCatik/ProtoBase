<div align="center">

# ProtoBase

**A domain-agnostic documentation and automation framework for CAD design and 3D fabrication projects.**

<br>

[![Documentation](https://img.shields.io/badge/documentation-Zensical-526CFE?logo=materialformkdocs\&logoColor=white)](#getting-started)
[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python\&logoColor=white)](https://www.python.org/)
[![Markdown](https://img.shields.io/badge/Documentation-Markdown-000000?logo=markdown\&logoColor=white)](https://www.markdownguide.org/)
[![CAD](https://img.shields.io/badge/Workflow-CAD-0078D4)](#)
[![3D Printing](https://img.shields.io/badge/Workflow-3D%20Printing-F58220)](#)
[![Project Status](https://img.shields.io/badge/status-active-success)](#)

</div>

---

## Overview

**ProtoBase** is a domain-agnostic documentation and automation skeleton designed to organize, validate, and preview CAD designs and 3D fabrication workflows.

It can be used as a foundation for projects such as:

* RC aircraft
* RC cars
* Drones
* Enclosures
* Mechanical assemblies
* Prototypes
* 3D-printable products

The framework was developed based on practical experience gained from managing and organizing a variety of CAD design and 3D printing projects.

---

## Getting Started

### 1. Set Up the Environment

Create a Python virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

#### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

#### Windows Command Prompt

```cmd
venv\Scripts\activate.bat
```

#### macOS and Linux

```bash
source venv/bin/activate
```

---

### 2. Install the Dependencies

```bash
pip install -r requirements.txt
```

---

### 3. Launch the Documentation Site

Navigate to the documentation directory:

```bash
cd instructions
```

Start the local Zensical development server:

```bash
zensical serve --dev-addr localhost:8000 --open
```

The documentation site will be available at:

```text
http://localhost:8000
```
