# PACK Interativo — Água, Funções Inorgânicas e Neutralização

<div align="center">
<img src="assets/hero_pack.png" alt="Pack Interativo Funções Inorgânicas e Neutralização">

Roteiro de Aprendizagem Interativo desenvolvido no padrão **PACK – Visão do Estudante (Plurall)** para o **Projeto Pré-Enem Digit@l MT (SEDUC-MT)** — Atividades Pós-ENEM 2026 (preparação para o ENEM 2027).

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?style=for-the-badge&logo=github)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)
[![Metodologia](https://img.shields.io/badge/Metodologia-Ativa-blueviolet?style=for-the-badge)](#)
[![ABP](https://img.shields.io/badge/ABP-Aprendizagem%20por%20Problemas-blue?style=for-the-badge)](#)

</div>

## 1. Dados Pedagógicos
- **Área do Conhecimento:** Ciências da Natureza e suas Tecnologias
- **Componente Curricular:** Química
- **Tema Recorrente no ENEM:** Água e Funções Inorgânicas: ácidos, bases, sais e reação de neutralização
- **Competências e Habilidades (Matriz ENEM):** C5H18, C7/H24 e C7/H27
- **Objeto de Conhecimento (Matriz):** "Água: ligação, estrutura e propriedades; Ácidos, Bases, Sais e Óxidos: definição, classificação, propriedades, formulação e nomenclatura; indicadores, condutibilidade elétrica e reação de neutralização."
 - **Problema Central (PBL):** "Caso da Fazenda Esperança (Sorriso-MT): Uma lavoura de soja apresenta folhas amareladas e raízes atrofiadas mesmo após adubação pesada. O laudo do solo aponta pH 4,5 (acidez elevada do Cerrado). Por que a água da chuva não resolve o problema e como um ""pó de pedra branca"" (calcário, CaCO3​) consegue ""destravar"" o solo?"
 - **Mecânica de Engajamento (GBL):** "Missão ""Operação pH Equilibrado"" (Detetives do Cerrado): O estudante inicia como Estagiário de Laboratório e avança coletando 3 Pistas de Campo (#partiu), desbloqueando 8 Evidências Científicas (Bora lá!) e vencendo 3 Desafios ENEM (E aí, entendeu?) para conquistar o selo Químico(a) de Campo Nível Ouro e liberar o laudo técnico final."
 - **Objetivo de Aprendizagem:** "Compreender o papel da água na ionização e dissociação de compostos inorgânicos, diferenciar ácidos, bases e sais por suas propriedades e fórmulas, e aplicar o conceito de reação de neutralização e caráter ácido-básico de sais para resolver situações-problema do agro mato-grossense, da saúde e do cotidiano (padrão ENEM)."


## 2. Arquitetura Técnica
- **HTML5 Semântico:** `<header>`, `<nav role="tablist">`, `<main>`, `<section role="tabpanel">` e atributos ARIA (WCAG AA).
- **CSS3 Responsivo:** Design System PACK baseado em variáveis CSS (`:root`), layout mobile-first com Flexbox/Grid e SVG inline (zero dependência de imagens externas quebradas).
- **JavaScript (ES6+):** Navegação sem recarregamento, barra de progresso dinâmica, acordeão de hipóteses, carrossel de microlearning (1/8 a 8/8), explorador de *hotspots* da micela, motor de quiz padrão ENEM (A–E) com feedback por distrator e integração xAPI (`H5P.externalDispatcher`).

## 3. Como Publicar no GitHub Pages
1. Crie um repositório público no GitHub (ex.: `pack-agua-funcao-inorg`).
2. Faça upload dos arquivos mantendo a estrutura de pastas (`index.html`, `docs/` e `README.md`).
3. Acesse **Settings → Pages**.
4. Em **Build and deployment → Source**, selecione **Deploy from a branch**.
5. Escolha a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Em poucos minutos, o roteiro estará acessível via `https://<seu-usuario>.github.io/pack-agua-funcao-inorg/`.

## 4. Integração com H5P / Moodle / Plurall
O arquivo `js/app.js` detecta automaticamente a presença do objeto global `window.H5P.externalDispatcher` para emitir eventos xAPI (`experienced`, `interacted`, `answered`, `completed`). Em hospedagem estática (GitHub Pages), opera em modo standalone registrando o log em `window.PACK_XAPI_LOG`.

## 5. Documentação Complementar
- [Relatório de Uso Responsável de IA](docs/RELATORIO_USO_IA.md)
- [Plano de Sprints (Pós-ENEM 2026)](docs/PLANO_DE_SPRINTS.md)

## 6. Como Citar
Se você utilizar este Objeto de Aprendizagem Digital (OAD) em suas aulas, formações ou pesquisas acadêmicas, por favor cite-o conforme o padrão abaixo:

**Formato ABNT (NBR 6023)**
```markdown
BALCAÇAR, Pâmella Araújo; THEODORO, Thais Silva Verão. PACK Interativo — Água, Funções Inorgânicas e Neutralização. Versão 1.0.0. [S. l.]: 
Zenodo, 2026. Software. DOI: 10.5281/zenodo.25847638. Disponível em: https://doi.org/10.5281/zenodo.25847638. Acesso em: 00 mês. 0000.
```

BibTeX
```BibTeX
@software{balcacar_2026_pack_agua_funcao_inorg,
  author       = {Balcaçar, Pâmella Araújo and Theodoro, Thais Silva Verão},
  title        = {{PACK Interativo — Água, Funções Inorgânicas e Neutralização}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {v1.0.0},
  doi          = {10.5281/zenodo.25847638},
  url          = {https://doi.org/10.5281/zenodo.25847638}
}
```

Os metadados completos de citação também estão disponíveis no arquivo CITATION.cff na raiz deste repositório.

## 7. Créditos

**Autoria:**
Pâmella Araújo Balcaçar — Secretaria de Estado de Educação de Mato Grosso (SEDUC-MT)
Thais Silva Verão Theodoro — Secretaria de Estado de Educação de Mato Grosso (SEDUC-MT)

🧬 Feito com carinho para os estudantes de Mato Grosso 🧬

<div>
  <img src="assets/biotech_edudesign.png" alt="Bio+Tech EduDesign" height="60">
  <img src="assets/pre_enem.png" alt="Pré-Enem Digit@l MT" height="60">
  <img src="assets/gov_mato_grosso.png" alt="Governo do Estado de Mato Grosso" height="60">
</div>

**"A ciência precisa de você — como sempre precisou das mulheres que a construíram."**
