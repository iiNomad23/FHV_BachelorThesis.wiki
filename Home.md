# Latex Setup Windows

- Install TexStudio
- Install Tex Live

- Code Listings:
  - minted
    - python -m pip install -U pygments
    - evtl. Python scripts zu PATH hinzufügen
    - Texstudio: options > configure > commands
      - PdfLatex -> pdflatex.exe -synctex=1 -interaction=nonstopmode --shell-escape %.tex
      
- Bib settings:
  - Texstudio: bibliography
    - Type -> BibLaTeX
  - Texstudio: options > configure > build
    - Default Bibliography Tool -> Biber
    
## LanguageTool setup

- LanguageTool Download:  
https://languagetool.org/download/

- Unzip the latest version and copy the folder into e.g.:  
`C:\texlive\`

- LanguageTool settings:  

![image](https://github.com/iiNomad23/FHV_BachelorThesis/assets/93211011/edaf0666-0eb2-461d-bb59-82132053968c)
