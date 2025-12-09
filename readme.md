# SecStruct Predictor

A deep learning powered tool for predicting protein secondary structure from raw amino acid sequences.  
This project uses a feedforward neural network trained on curated datasets to classify each residue as **alpha-helix (h)**, **beta-sheet (e)**, or **coil (_)** based solely on local sequence patterns.

**Author:** Kent Gholson  
**Repository:** https://github.com/kentgholson/secstruct-predictor

---

## Overview

Protein secondary structure describes the local conformations formed by the polypeptide backbone.  
SecStruct Predictor provides:

- Per-residue prediction of helix, sheet, or coil  
- A simple graphical interface for interactive use  
- A complete training pipeline for custom datasets  
- A compact and interpretable neural network model  
- Support for customizable window sizes and hyperparameters  

This tool is ideal for learning, teaching, and exploring machine learning approaches in structural bioinformatics.

---

## Features

### 🧬 Deep Learning Model
- Feedforward neural network using sliding-window sequence encoding  
- Predicts residue-level structural classes  
- Includes a ready-to-use pre-trained model  

### 🖥️ Graphical User Interface
- Input sequences manually or load from file  
- Generate random sequences for testing  
- Run predictions with a single click  
- Visualize output in a structured and intuitive panel  

### 🔧 Train Your Own Model
- Full training script included  
- Adjustable hyperparameters  
- Produces an `.h5` model compatible with the GUI  

---

## Installation

```bash
# Clone the repository
git clone https://github.com/kentgholson/secstruct-predictor
cd secstruct-predictor

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate     # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

