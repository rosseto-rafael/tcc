# Resumo da Apresentação - TCC Modernização do OMT-G Designer

## ✅ Apresentação Criada com Sucesso!

A apresentação foi gerada com **23 slides** organizados em 8 seções de conteúdo, conforme solicitado.

### Estrutura da Apresentação

1. **Capa** (1 slide)
   - Título do projeto
   - Autor e instituição

2. **Sumário** (1 slide)
   - Índice automático com todas as seções

3. **Formulação do Problema** (3 slides)
   - Contexto do OMT-G Designer
   - Problemas identificados (dependência AST-PostGIS, código legado)
   - Questão central e hipótese do trabalho

4. **Fundamentação Teórica** (4 slides)
   - O Modelo OMT-G: primitivas e relacionamentos espaciais
   - Bancos de Dados Geográficos: PostgreSQL/PostGIS, Oracle Spatial, MySQL
   - A extensão AST-PostGIS e suas limitações

5. **Objetivos** (3 slides)
   - Objetivo geral
   - Objetivos específicos (divididos em 2 slides)

6. **Justificativa** (3 slides)
   - Contexto e relevância do projeto
   - Benefícios técnicos e para a comunidade
   - Contribuição científica e educacional

7. **Metodologia** (4 slides)
   - Levantamento e análise
   - Arquitetura e reengenharia
   - Mapeamento sem AST-PostGIS
   - Avaliação experimental e documentação

8. **Cronograma** (1 slide)
   - 9 atividades principais do projeto

9. **Referências** (3 slides)
   - Bibliografia em formato ABNT

### Informações Técnicas

- **Formato**: Beamer (LaTeX)
- **Tema**: Warsaw
- **Proporção**: 16:9 (widescreen)
- **Idioma**: Português (Brasil)
- **Referências**: Estilo ABNT
- **Arquivo gerado**: `main.pdf` (252 KB, 23 páginas)

### O que foi implementado

✅ Estrutura modular com arquivos separados por seção
✅ Sumário automático
✅ Citações em formato ABNT
✅ Layout profissional com tema Warsaw
✅ Conteúdo conciso e objetivo
✅ Navegação entre seções
✅ Rodapé com autor e título
✅ README com instruções completas

### Conteúdo Baseado em

- Anteprojeto TCC (objetivos, justificativa, metodologia, cronograma)
- Revisão Bibliográfica (fundamentação teórica sobre OMT-G, SGBDs espaciais)
- Modelo do exemplo de apresentação fornecido

### Próximos Passos Recomendados

1. **Personalize o autor**: Edite `1-title-page/custom.tex` e substitua "Rafael [Seu Nome]" pelo seu nome completo

2. **Adicione o logo da UNESP**:
   - Copie manualmente o arquivo `unesp.png` para `images/`
   - Descomente a linha do logo em `1-title-page/custom.tex`

3. **Revise o conteúdo**:
   - Ajuste textos se necessário
   - Adicione figuras ou diagramas aos slides (recomendado para slides de fundamentação teórica)

4. **Adicione imagens/diagramas** (opcional mas recomendado):
   - Diagrama do modelo OMT-G
   - Arquitetura do sistema proposto
   - Comparação entre abordagens

5. **Pratique a apresentação**:
   - Tempo estimado: 8-12 minutos para apresentação oral
   - Prepare-se para perguntas sobre metodologia e experimentos

### Arquivos Importantes

```
apresentacao-tcc/
├── main.pdf                    ← ARQUIVO FINAL DA APRESENTAÇÃO
├── main.tex                    ← Arquivo principal
├── README.md                   ← Instruções detalhadas
├── RESUMO_APRESENTACAO.md      ← Este arquivo
├── referencias.bib             ← Referências bibliográficas
├── 1-title-page/
│   └── custom.tex              ← Capa (edite seu nome aqui)
└── 2-content/
    ├── 1-introducao.tex        ← Problema e contexto
    ├── 2-fundamentacao.tex     ← Teoria (OMT-G, SGBDs)
    ├── 3-objetivos.tex         ← Objetivos
    ├── 4-justificativa.tex     ← Justificativa
    ├── 5-metodologia.tex       ← Metodologia
    ├── 6-cronograma.tex        ← Cronograma
    └── 7-referencias.tex       ← Referências
```

### Como Compilar

```bash
cd apresentacao-tcc
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

Ou simplesmente:
```bash
cd apresentacao-tcc
latexmk -pdf main.tex
```

### Observações

- A apresentação está focada em ser **breve, sucinta e concisa** conforme solicitado
- Cada slide contém informações essenciais sem sobrecarregar
- O conteúdo é apropriado para uma amostra científica
- As referências bibliográficas estão devidamente citadas

**A apresentação está pronta para uso!** 🎉

Apenas personalize seu nome e, opcionalmente, adicione o logo da UNESP e imagens ilustrativas.

