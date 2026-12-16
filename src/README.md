# CV source

`cv.html` renders to `Anton_Tkachuk_CV.pdf` with WeasyPrint and Fira Sans (Google Fonts) in `fonts/`:

```
python -c "import weasyprint; weasyprint.HTML(\"cv.html\", base_url=\".\").write_pdf(\"../Anton_Tkachuk_CV.pdf\")"
```
