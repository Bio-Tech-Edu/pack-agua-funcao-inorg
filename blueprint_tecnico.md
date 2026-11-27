# 4. Blueprint Técnico (HTML5 + CSS3 + JS + H5P) + Módulo Botão PDF Dinâmico

## 4.1 Mapeamento de Componentes H5P, Eventos xAPI e Estratégia de Impressão

| Seção do PACK | Objeto H5P Correspondente | Eventos xAPI Emitidos (verb) | Comportamento no PDF Dinâmico |
|--|--|--|--|
|Container Geral | H5P Interactive Book / H5P Column | experienced (troca de aba)| Oculta barra de abas; renderiza cabeçalho SEDUC-MT + todas as 3 etapas em sequência.|
|Etapa 1: #partiu | Text + Image/SVG + Dialog Cards | interacted (virada de carta / hipótese) | Expande automaticamente as 3 Cartas de Pistas (frente + verso) em grade com break-inside: avoid.|
|Etapa 2: Bora lá! | Course Presentation (1/8–8/8) + Image Hotspots + Image Juxtaposition | "progressed (avanço de slide), interacted (hotspots/comparador)" | "Desdobra todos os 8 slides empilhados, gera tabela-legenda automática dos 6 hotspots de pH e exibe Antes. Depois lado a lado + bloco de ponte híbrida (PhET)."|
|"Etapa 3: E aí, entendeu?" | Question Set (Multiple Choice A–E),"answered (com success, response, score), completed" | Mantém as 3 questões limpas para resolução manual e gera automaticamente o Encarte Final de Gabarito e Distratores em nova página (break-before: page).|