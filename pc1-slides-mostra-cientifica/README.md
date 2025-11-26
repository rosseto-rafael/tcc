# Apresentação TCC - Modernização do OMT-G Designer

Esta apresentação foi criada para apresentar o projeto de TCC sobre a modernização do OMT-G Designer, focando na eliminação da dependência da extensão AST-PostGIS e migração tecnológica.

## Estrutura da Apresentação

A apresentação contém os seguintes slides:

1. **Capa** - Título, autor e instituição
2. **Formulação do Problema** - Contexto e problema a ser resolvido (3 slides)
3. **Fundamentação Teórica** - Modelo OMT-G, SGBDs espaciais e AST-PostGIS (4 slides)
4. **Objetivos** - Objetivo geral e específicos (3 slides)
5. **Justificativa** - Importância e benefícios do projeto (3 slides)
6. **Metodologia** - Plano de trabalho e abordagens (4 slides)
7. **Cronograma** - Atividades planejadas (1 slide)
8. **Referências** - Bibliografia citada (1 slide)

**Total: Aproximadamente 20 slides (8 seções de conteúdo + sumário + referências)**

## Nota Importante sobre o Logo

O logo da UNESP está temporariamente comentado no arquivo `1-title-page/custom.tex` devido a problemas de corrupção durante a cópia automática. Para adicionar o logo:

1. Copie manualmente o arquivo `unesp.png` de um dos outros projetos para a pasta `images/`
2. Descomente a linha `% \logo{\includegraphics[height=0.5cm]{images/unesp.png}}` no arquivo `1-title-page/custom.tex`
3. Recompile a apresentação

## Como Compilar

### Usando latexmk (Recomendado)

```bash
cd apresentacao-tcc
latexmk -pdf main.tex
```

### Usando pdflatex manualmente

```bash
cd apresentacao-tcc
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

### Limpeza de arquivos auxiliares

```bash
latexmk -c
```

## Requisitos

- LaTeX (TeX Live, MiKTeX ou similar)
- Pacotes necessários:
  - beamer
  - biblatex com estilo ABNT
  - graphicx
  - babel (portugês/brasileiro)
  - inputenc

## Personalização

### Alterar informações do autor

Edite o arquivo `1-title-page/custom.tex` e altere:
- Nome do autor
- Data (ou use `\today` para data automática)

### Modificar conteúdo

Os slides estão organizados em arquivos separados no diretório `2-content/`:
- `1-introducao.tex` - Introdução e formulação do problema
- `2-fundamentacao.tex` - Fundamentação teórica
- `3-objetivos.tex` - Objetivos do projeto
- `4-justificativa.tex` - Justificativa
- `5-metodologia.tex` - Metodologia e plano de trabalho
- `6-cronograma.tex` - Cronograma de execução
- `7-referencias.tex` - Referências bibliográficas

### Adicionar imagens

Coloque as imagens no diretório `images/` e referencie usando:
```latex
\includegraphics[width=\linewidth]{images/nome-da-imagem.png}
```

### Modificar referências

Edite o arquivo `referencias.bib` para adicionar, remover ou modificar citações bibliográficas.

## Estrutura de Diretórios

```
apresentacao-tcc/
├── main.tex                # Arquivo principal
├── panqueques.sty          # Configurações do tema beamer
├── referencias.bib         # Referências bibliográficas
├── latexmkrc              # Configuração do latexmk
├── 1-title-page/          # Capa da apresentação
│   └── custom.tex
├── 2-content/             # Slides de conteúdo
│   ├── 1-introducao.tex
│   ├── 2-fundamentacao.tex
│   ├── 3-objetivos.tex
│   ├── 4-justificativa.tex
│   ├── 5-metodologia.tex
│   ├── 6-cronograma.tex
│   └── 7-referencias.tex
├── images/                # Imagens da apresentação
│   └── unesp.png
└── abnt/                  # Estilos ABNT para bibliografia
```

## Observações

- A apresentação usa o tema Warsaw do Beamer
- O formato é widescreen (16:9) - para mudar para 4:3, remova `aspectratio=169` em `main.tex`
- As referências seguem o padrão ABNT
- O logo da UNESP aparece no canto superior de cada slide

## Dicas para Apresentação

- Mantenha cada slide conciso e objetivo
- Use apontador laser ou setas para destacar informações importantes
- Pratique a apresentação para respeitar o tempo máximo
- Prepare-se para perguntas sobre metodologia e resultados esperados

