# Apresentação Banca Inicial TCC - Modernização do OMT-G Designer

Esta apresentação foi criada para a **banca inicial do TCC** sobre a modernização do OMT-G Designer, focando na eliminação da dependência da extensão AST-PostGIS e migração tecnológica de Java para Python.

## Estrutura da Apresentação

A apresentação contém **10 slides**, organizados de forma concisa:

1. **Capa** - Título, autor, orientadores e instituição
2. **Contexto e Problema** - OMT-G Designer e problemas identificados
3. **Objetivos** - Objetivo geral e objetivos específicos (2 slides)
4. **Justificativa** - Relevância acadêmica, benefícios técnicos e contribuição científica
5. **Fundamentação Teórica - OMT-G** - Modelo OMT-G e suas características
6. **Fundamentação Teórica - SGBDs** - PostgreSQL/PostGIS, Oracle Spatial e MySQL
7. **Metodologia - Parte 1** - Levantamento, análise e projeto da arquitetura
8. **Metodologia - Parte 2** - Implementação, validação e avaliação
9. **Cronograma** - Atividades planejadas ao longo de 8 meses
10. **Referências** - Bibliografia citada

**Total: 10 slides** (formato breve para banca inicial)

## Como Compilar

### Usando latexmk (Recomendado)

```bash
cd apresentacao-banca-inicial
latexmk -pdf main.tex
```

### Usando pdflatex manualmente

```bash
cd apresentacao-banca-inicial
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
  - babel (português/brasileiro)
  - inputenc
  - ragged2e

## Estrutura de Diretórios

```
apresentacao-banca-inicial/
├── main.tex              # Arquivo principal
├── referencias.bib       # Referências bibliográficas
├── latexmkrc            # Configuração do latexmk
├── README.md            # Este arquivo
├── config/              # Configurações do tema
│   └── theme.sty        # Tema e estilo Beamer
├── slides/              # Slides da apresentação
│   ├── 01-capa.tex
│   ├── 02-contexto-problema.tex
│   ├── 03-objetivos.tex
│   ├── 04-justificativa.tex
│   ├── 05-fundamentacao-omtg.tex
│   ├── 06-fundamentacao-sgbds.tex
│   ├── 07-metodologia-parte1.tex
│   ├── 08-metodologia-parte2.tex
│   ├── 09-cronograma.tex
│   └── 10-referencias.tex
└── images/              # Imagens da apresentação
    └── unesp.png        # Logo da UNESP (adicionar manualmente)
```

## Personalização

### Adicionar o logo da UNESP

1. Copie o arquivo `unesp.png` de um dos outros projetos para a pasta `images/`
2. A linha do logo já está configurada em `slides/01-capa.tex`
3. Recompile a apresentação

**Nota**: Se o logo não estiver disponível, comente a linha no arquivo `slides/01-capa.tex`:
```latex
% \logo{\includegraphics[height=0.5cm]{images/unesp.png}}
```

### Modificar conteúdo

Cada slide está em um arquivo separado no diretório `slides/`. Edite o arquivo correspondente ao slide que deseja modificar.

### Adicionar imagens

Coloque as imagens no diretório `images/` e referencie usando:
```latex
\includegraphics[width=\linewidth]{images/nome-da-imagem.png}
```

### Modificar referências

Edite o arquivo `referencias.bib` para adicionar, remover ou modificar citações bibliográficas.

## Observações

- A apresentação usa o tema **Warsaw** do Beamer
- O formato é **widescreen (16:9)** - para mudar para 4:3, remova `aspectratio=169` em `main.tex`
- As referências seguem o padrão **ABNT**
- O rodapé mostra o autor e o título em cada slide
- Os slides são concisos e focados na proposta do TCC

## Dicas para a Apresentação

- **Tempo estimado**: 8-10 minutos de apresentação
- Foque nos problemas e na solução proposta
- Esteja preparado para perguntas sobre:
  - Viabilidade técnica da eliminação da AST-PostGIS
  - Cronograma e entregáveis
  - Metodologia de avaliação
  - Diferencial em relação a trabalhos relacionados
- Pratique a apresentação para respeitar o tempo disponível

## Conteúdo Baseado em

- Revisão bibliográfica do TCC (modelo OMT-G, SGBDs espaciais, modernização de software)
- Objetivos e metodologia do anteprojeto
- Slides da apresentação da Mostra Científica (versão condensada)

## Autor

**Rafael Bassi Rosseto**  
Orientadora: Profa. Dra. Ana Paula Marques Ramos  
Orientador: Prof. Dr. Danillo Roberto Pereira

Universidade Estadual Paulista "Júlio de Mesquita Filho"  
Faculdade de Ciência e Tecnologia  
Curso de Ciência da Computação

