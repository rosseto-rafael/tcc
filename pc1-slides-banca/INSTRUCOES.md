# ✅ Apresentação Criada com Sucesso!

## Resumo

Foi criada uma **apresentação em slides de 10 páginas** para a banca inicial do TCC sobre "Modernização do OMT-G Designer: Eliminação da Dependência AST-PostGIS e Migração Tecnológica".

## Estrutura da Apresentação

### Slides Criados:

1. **Capa** - Título, autor (Rafael Bassi Rosseto), orientadores e data
2. **Contexto e Problema** - Apresentação do OMT-G Designer e problemas identificados
3. **Objetivo Geral** - Descrição do objetivo principal do TCC
4. **Objetivos Específicos** - Detalhamento dos 5 objetivos específicos
5. **Justificativa** - Relevância acadêmica, benefícios técnicos e contribuição científica
6. **Fundamentação - OMT-G** - Modelo conceitual e suas características
7. **Fundamentação - SGBDs** - PostgreSQL/PostGIS, Oracle Spatial e MySQL
8. **Metodologia (Parte 1)** - Levantamento, análise e projeto da arquitetura
9. **Metodologia (Parte 2)** - Implementação, validação e avaliação
10. **Cronograma** - Tabela com atividades distribuídas em 8 meses
11-13. **Referências** - Bibliografia em formato ABNT (9 referências citadas)

**Total**: 13 páginas (10 de conteúdo + 3 de referências)

## Arquivos Gerados

✅ `main.pdf` - **APRESENTAÇÃO FINAL** (234 KB, pronta para uso)
✅ `main.tex` - Arquivo principal LaTeX
✅ `referencias.bib` - Referências bibliográficas em formato BibTeX
✅ `latexmkrc` - Configuração do latexmk
✅ `README.md` - Documentação completa do projeto
✅ `config/theme.sty` - Configurações do tema Beamer Warsaw
✅ `slides/*.tex` - 10 arquivos de slides individuais
✅ `images/unesp.png` - Logo da UNESP (já incluído)

## Características da Apresentação

- **Tema**: Warsaw (profissional e acadêmico)
- **Formato**: 16:9 (widescreen)
- **Idioma**: Português (Brasil)
- **Citações**: Formato ABNT
- **Logo**: UNESP (já incluído e funcionando)
- **Rodapé**: Autor e título em cada slide

## Como Visualizar

Abra o arquivo:
```
apresentacao-banca-inicial/main.pdf
```

## Como Recompilar (se necessário)

### Opção 1: Usando latexmk (recomendado)
```bash
cd apresentacao-banca-inicial
latexmk -pdf main.tex
```

### Opção 2: Manualmente
```bash
cd apresentacao-banca-inicial
pdflatex main.tex
biber main
pdflatex main.tex
pdflatex main.tex
```

## Personalizações Sugeridas

### 1. Verificar informações pessoais
Edite `slides/01-capa.tex` e confirme:
- Nome completo está correto
- Nomes dos orientadores estão corretos
- Data está adequada

### 2. Adicionar figuras (opcional mas recomendado)
Para tornar a apresentação mais visual, considere adicionar:
- **Slide 6** (Fundamentação OMT-G): Diagrama exemplo de modelo OMT-G
- **Slide 7** (SGBDs): Logos ou diagramas dos SGBDs
- **Slide 8-9** (Metodologia): Fluxograma ou diagrama de arquitetura

Para adicionar imagens:
```latex
\begin{figure}
  \centering
  \includegraphics[width=0.7\linewidth]{images/nome-da-imagem.png}
  \caption{Legenda da imagem}
\end{figure}
```

### 3. Ajustar cronograma
O cronograma atual está genérico. Edite `slides/09-cronograma.tex` para:
- Ajustar os prazos conforme seu plano real
- Adicionar ou remover atividades
- Especificar meses exatos (ex: Jan-Fev ao invés de Mês 1-2)

## Dicas para a Apresentação

### Tempo
- **10 slides** = aproximadamente **8-10 minutos** de apresentação
- Mantenha **~1 minuto por slide** de conteúdo
- Reserve tempo para perguntas da banca

### Pontos-chave a enfatizar
1. **Problema claro**: Dependência problemática da AST-PostGIS
2. **Solução viável**: Uso de recursos nativos do PostGIS
3. **Benefício**: Facilitar adoção da ferramenta
4. **Metodologia sólida**: Engenharia reversa + redesign + avaliação

### Prepare-se para perguntas sobre
- Como você vai implementar restrições espaciais sem AST-PostGIS?
- Quais métricas usará para avaliar sucesso da modernização?
- Por que escolher Python em vez de manter Java?
- Qual a viabilidade técnica do cronograma?
- Como garantir equivalência funcional entre versões?

## Conteúdo Baseado Em

- ✅ Revisão bibliográfica do TCC (pc1-revisao-bibliografica)
- ✅ Slides da Mostra Científica (pc1-slides-mostra-cientifica)
- ✅ Objetivos e metodologia do anteprojeto
- ✅ Fundamentação teórica sobre OMT-G, SGBDs espaciais e modernização

## Próximos Passos

1. ✅ **Revise o conteúdo** - Leia todos os slides e ajuste se necessário
2. ✅ **Pratique a apresentação** - Cronometre para ficar em ~10 minutos
3. ⚠️ **Considere adicionar imagens** - Deixa mais visual e profissional
4. ✅ **Prepare respostas** - Antecipe perguntas da banca
5. ✅ **Teste o equipamento** - Verifique projetor e resolução

## Estrutura de Diretórios

```
apresentacao-banca-inicial/
├── main.pdf              ⭐ ARQUIVO FINAL DA APRESENTAÇÃO
├── main.tex              
├── referencias.bib       
├── latexmkrc            
├── README.md            
├── INSTRUCOES.md        ⭐ ESTE ARQUIVO
├── config/
│   └── theme.sty        
├── slides/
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
└── images/
    └── unesp.png        ✅ Logo incluído
```

## Observações Finais

- A apresentação está **concisa e focada** conforme solicitado (10 slides)
- O conteúdo é **apropriado para banca inicial** (proposta, não resultados)
- As referências estão **devidamente formatadas em ABNT**
- O logo da UNESP **já está incluído e funcionando**
- A compilação foi **bem-sucedida sem erros**

---

**🎉 A apresentação está pronta para uso!**

Boa sorte na banca inicial! 🍀

