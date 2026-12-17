# Surfactants – Interactive Molecular Visualization

An interactive educational tool developed by **Prof. Marcos Autuori** to support the teaching of chemistry, with an emphasis on the relationship between molecular structure and the properties of surfactants.

## Launch the application

[Open Surfactants – Interactive Molecular Visualization](https://marcosautuori.github.io/Surfactants-Interactive-Molecular-Visualization/)

## Educational objectives

The application allows students and teachers to explore the molecular structures of surfactants and investigate how their structural characteristics relate to their behavior.

In particular, it supports the study of:

- Hydrophilic head groups and hydrophobic hydrocarbon chains.
- The amphiphilic nature of surfactants.
- Molecular polarity, functional groups and formal charges.
- Structural differences between anionic, cationic, nonionic and amphoteric surfactants.

## Features

- Selection of predefined molecular structures from four surfactant categories.
- Manual input of molecular structures using SMILES (Simplified Molecular Input Line Entry System).
- Interactive three-dimensional molecular visualization using JSmol/Jmol.
- Two molecular representation styles:
  - **Ball-and-stick:** emphasizes atomic connectivity and three-dimensional geometry.
  - **Wireframe (clean):** simplifies the molecular representation by hiding hydrogen atoms and labeling non-carbon atoms.

## How to use

1. Select one of the predefined molecules, or enter a SMILES string and click **Select**.
2. Choose either **Ball-and-stick** or **Wireframe (clean)**.
3. Explore the molecular structure interactively in the visualization window.
4. Compare molecules from different categories, paying particular attention to their polar head groups and nonpolar chains.

The predefined structures are intended as educational representations. Some are simplified, and counterions may be omitted to emphasize the structure of the surfactant ion.

## Run locally

The application requires no local installation of Python, Node.js or other development tools.

Clone the repository:

```bash
git clone https://github.com/MarcosAutuori/Surfactants-Interactive-Molecular-Visualization.git
cd Surfactants-Interactive-Molecular-Visualization
```

Open `index.html` in a web browser.

An internet connection is required for molecular visualization because the application uses an externally hosted JSmol service.

## Technologies

- HTML, CSS and JavaScript
- SMILES molecular notation
- [Jmol / JSmol](https://chemapps.stolaf.edu/jmol/) – open-source molecular visualization software

## Credits

- **Content selection and organization:** Prof. Marcos Autuori
- **Interface development:** assisted by artificial intelligence
- **Molecular visualization:** Jmol/JSmol scientific software community

This project is intended for educational purposes in chemistry.
