
## 🧾 Código Python para Gerar Relatório ABNT em PDF

Abaixo está um script em Python que usa as bibliotecas **reportlab** para criar um PDF com estrutura pronta de relatório ABNT. Você só precisa editar o conteúdo entre os comentários `# ===== PREENCHER AQUI =====` para inserir seus dados.

> ⚠️ Certifique-se de instalar antes as dependências com:
>
> ```
> pip install reportlab
> ```

---

> 🔹 Você só vai editar os blocos marcados como `# ===== PREENCHER AQUI =====`

```python
from reportlab.lib.pagesizes import A4
from reportlab.lib.styles import getSampleStyleSheet, ParagraphStyle
from reportlab.lib.enums import TA_CENTER, TA_JUSTIFY
from reportlab.lib.units import cm
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, PageBreak
from reportlab.platypus.tableofcontents import TableOfContents

# ===== CONFIGURAÇÕES DO DOCUMENTO =====
doc = SimpleDocTemplate(
    "relatorio_abnt_formatado.pdf",
    pagesize=A4,
    rightMargin=2*cm,
    leftMargin=3*cm,
    topMargin=2*cm,
    bottomMargin=2*cm
)

styles = getSampleStyleSheet()

# ===== ESTILOS =====
styles.add(ParagraphStyle(
    name="CapaTitulo",
    fontName="Times-Bold",
    fontSize=16,
    leading=20,
    alignment=TA_CENTER,
    spaceAfter=12
))

styles.add(ParagraphStyle(
    name="CapaTexto",
    fontName="Times-Roman",
    fontSize=12,
    leading=18,
    alignment=TA_CENTER
))

styles.add(ParagraphStyle(
    name="Corpo",
    fontName="Times-Roman",
    fontSize=12,
    leading=18,  # 1,5 espaçamento
    alignment=TA_JUSTIFY,
    spaceAfter=12
))

styles.add(ParagraphStyle(
    name="TituloSecao",
    fontName="Times-Bold",
    fontSize=12,
    leading=18,
    spaceBefore=12,
    spaceAfter=6
))

styles.add(ParagraphStyle(
    name="Referencia",
    fontName="Times-Roman",
    fontSize=12,
    leading=18,
    leftIndent=0,
    spaceAfter=6
))

story = []

# ==========================================================
# ===================== CAPA ================================
# ==========================================================

# ===== PREENCHER AQUI =====
titulo = "TÍTULO DO RELATÓRIO"
autor = "Nome do Autor"
instituicao = "Instituição / Empresa"
cidade = "Cidade"
ano = "2026"

story.append(Spacer(1, 6*cm))
story.append(Paragraph(titulo, styles["CapaTitulo"]))
story.append(Spacer(1, 2*cm))
story.append(Paragraph(autor, styles["CapaTexto"]))
story.append(Spacer(1, 0.5*cm))
story.append(Paragraph(instituicao, styles["CapaTexto"]))
story.append(Spacer(1, 6*cm))
story.append(Paragraph(f"{cidade} – {ano}", styles["CapaTexto"]))
story.append(PageBreak())

# ==========================================================
# ================= FOLHA DE ROSTO =========================
# ==========================================================

# ===== PREENCHER AQUI =====
descricao_trabalho = (
    "Relatório técnico apresentado como requisito para avaliação "
    "na disciplina XXXX do curso XXXX."
)

story.append(Paragraph(titulo, styles["CapaTitulo"]))
story.append(Spacer(1, 2*cm))
story.append(Paragraph(autor, styles["CapaTexto"]))
story.append(Spacer(1, 3*cm))
story.append(Paragraph(descricao_trabalho, styles["Corpo"]))
story.append(Spacer(1, 4*cm))
story.append(Paragraph(f"{cidade} – {ano}", styles["CapaTexto"]))
story.append(PageBreak())

# ==========================================================
# ===================== SUMÁRIO =============================
# ==========================================================

toc = TableOfContents()
toc.levelStyles = [
    ParagraphStyle(
        name="TOC",
        fontName="Times-Roman",
        fontSize=12,
        leading=18,
        leftIndent=0,
        firstLineIndent=-20,
        spaceBefore=6
    )
]

story.append(Paragraph("SUMÁRIO", styles["TituloSecao"]))
story.append(Spacer(1, 12))
story.append(toc)
story.append(PageBreak())

# ==========================================================
# ===================== INTRODUÇÃO =========================
# ==========================================================

# ===== PREENCHER AQUI =====
introducao_texto = """
COLE AQUI SUA INTRODUÇÃO.
Este texto já ficará em fonte 12, espaçamento 1,5 e justificado.
"""

story.append(Paragraph("1 INTRODUÇÃO", styles["TituloSecao"]))
story.append(Paragraph(introducao_texto, styles["Corpo"]))
story.append(PageBreak())

# ==========================================================
# ===================== DESENVOLVIMENTO ====================
# ==========================================================

# ===== PREENCHER AQUI =====
desenvolvimento_texto = """
COLE AQUI O DESENVOLVIMENTO.
Inclua metodologia, procedimentos, resultados e discussão.
"""

story.append(Paragraph("2 DESENVOLVIMENTO", styles["TituloSecao"]))
story.append(Paragraph(desenvolvimento_texto, styles["Corpo"]))
story.append(PageBreak())

# ==========================================================
# ================= CONSIDERAÇÕES FINAIS ===================
# ==========================================================

# ===== PREENCHER AQUI =====
conclusao_texto = """
COLE AQUI SUAS CONSIDERAÇÕES FINAIS.
"""

story.append(Paragraph("3 CONSIDERAÇÕES FINAIS", styles["TituloSecao"]))
story.append(Paragraph(conclusao_texto, styles["Corpo"]))
story.append(PageBreak())

# ==========================================================
# ===================== REFERÊNCIAS ========================
# ==========================================================

# ===== PREENCHER AQUI =====
referencias = [
    "SOBRENOME, Nome. Título do livro: subtítulo. Edição. Cidade: Editora, ano.",
    "SOBRENOME, Nome. Título do artigo. Nome da Revista, v. X, n. X, p. XX–XX, ano."
]

story.append(Paragraph("REFERÊNCIAS", styles["TituloSecao"]))

for ref in referencias:
    story.append(Paragraph(ref, styles["Referencia"]))

# ==========================================================
# ===================== BUILD ==============================
# ==========================================================

doc.build(story)

print("Relatório ABNT gerado com sucesso!")
```
---

## ✅ Como Usar o Código

1. **Abra o script no seu editor de código (VS Code, PyCharm, etc.).**
2. **Substitua os textos entre `# ===== PREENCHER AQUI =====`** pelas suas informações e conteúdo real.
3. **Execute o script com Python**:

   ```
   python seu_script.py
   ```
4. O PDF será gerado como `relatorio_abnt_exemplo.pdf`.

---

## 🛠️ Dicas Extras

* Use **Times New Roman tamanho 12** — norma comum ABNT;
* Você pode incluir automaticamente as **listas de figuras/tabelas** depois que for adicionando gráficos ao relatório; 
**
