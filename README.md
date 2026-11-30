# Extensão Biotecnologia Vermelha

Plataforma educacional multipage dedicada ao estudo do DNA, do diagnóstico molecular e da genética forense.

[![UFPA](https://img.shields.io/badge/UFPA-FABIOTEC-FFCC00?style=for-the-badge&logo=google-scholar&logoColor=black)](https://www.ufpa.br)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-r128-black?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Tactical_Biotech-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Web Audio API](https://img.shields.io/badge/Web_Audio-Procedural_Engine-yellow?style=for-the-badge)](https://developer.mozilla.org/pt-BR/docs/Web/API/Web_Audio_API)

## Visão geral

A plataforma **Extensão Biotecnologia Vermelha** foi desenvolvida nas atividades de Extensão Universitária da Faculdade de Biotecnologia (FABIOTEC) do Instituto de Ciências Biológicas (ICB) da Universidade Federal do Pará (UFPA).

O site apresenta o conteúdo do pôster acadêmico **Biotecnologia Vermelha: DNA e Diagnóstico** em 6 módulos independentes, reunindo cartões ilustrados em SVG ("caixinhas"), simulações de bancada, modelos 3D em tempo real e jogos educativos.

## Arquitetura em 6 módulos

Para manter a leitura organizada tanto no computador quanto no celular, o portal principal divide o conteúdo em 6 módulos acessíveis pela barra de navegação, pelo menu mobile e pelos botões `← Módulo Anterior` e `Próximo Módulo →`:

```text
├── 01. Módulo 1: DNA, a Molécula da Vida (Hélice 3D + Nucleotídeos + 4 Caixinhas Ilustradas + Regra de Chargaff)
├── 02. Módulo 2: DNA e Diagnóstico de Doenças (Biotecnologia Vermelha em 4 Caixinhas + Comparador Clínico)
├── 03. Módulo 3: Genética Forense (Perícia Criminal em 4 Caixinhas + Simulador de Paternidade STR)
├── 04. Módulo 4: Missão Laboratório (5 etapas: Coleta, Extração, PCR, Eletroforese e Comparação)
├── 05. Módulo 5: Jogos (3 atividades: Montagem da Fita, Jogo da Memória e Quiz de Verdadeiro ou Falso)
└── 06. Módulo 6: Casos Solucionados (5 estudos de medicina diagnóstica e perícia)
```

### 1. Módulo 1: DNA, a Molécula da Vida (`Three.js` + Caixinhas Ilustradas)
- Visualizador 3D (`DNA3DViewer`) com 3 modos:
  - `DUPLA HÉLICE`: estrutura antiparalela completa com esqueleto açúcar-fosfato, anéis químicos (purinas de 2 anéis e pirimidinas de 1 anel) e pontes de hidrogênio.
  - `FITA SIMPLES`: isolamento de fita única exposta (referência de RNA e sonda molecular).
  - `NUCLEOTÍDEOS`: animação 3D que mostra os nucleotídeos livres formando os pares de bases (`A=T` e `C≡G`) com pontes de hidrogênio e se separando em ciclo contínuo (hibridização e desnaturação).
- 4 caixinhas ilustradas (`PASSO 01` a `PASSO 04`) com diagramas SVG e terminal interativo da Regra de Chargaff (`A`, `T`, `C`, `G` e comparação com `U` no RNA).

### 2. Módulo 2: DNA e Diagnóstico de Doenças (Biotecnologia Vermelha)
- 4 caixinhas ilustradas com diagramas vetoriais:
  1. Alterações genéticas e doenças hereditárias (mutação pontual SNP no gene *HBB* e anemia falciforme);
  2. Diagnóstico molecular precoce e RT-qPCR clínica (curvas de fluorescência Ct e superação da janela imunológica);
  3. Terapias gênicas e edição molecular (CRISPR-Cas9 com vetores virais, Cas9 + gRNA e células CAR-T);
  4. Farmacogenômica e medicina personalizada (ajuste de dose por perfil *CYP450 / DPYD* e vacinas de mRNA).
- Comparador clínico de biomarcadores genéticos (*HBB*, *BRCA1/2*, *DPYD*).

### 3. Módulo 3: Genética Forense (Perícia e Identificação Humana)
- 4 caixinhas ilustradas com diagramas vetoriais forenses:
  1. DNA na cena do crime e cadeia de custódia (coleta de vestígios e prevenção de contaminação);
  2. Marcadores STR (*Short Tandem Repeats*) e padrão CODIS (repetições em tandem `[AGAT]n`);
  3. Testes de paternidade e herança mendeliana (50% de alelos maternos e 50% de alelos paternos);
  4. Pessoas desaparecidas, desastres e DNA mitocondrial (mtDNA) em amostras degradadas.
- Simulador prático de teste de paternidade por STRs (*D3S1358*, *vWA*, *FGA*).

### 4. Módulo 4: Missão Laboratório (Protocolo em 5 etapas)
Simulador passo a passo:
1. **Fase 01 (Coleta):** cena em SVG em que o swab estéril esfrega o vestígio biológico para absorver células nucleadas e transferir a amostra ao microtubo `#CSI-042`.
2. **Fase 02 (Extração):** esquema citológico de uma célula eucariótica (membrana plasmática em bicamada lipídica, citoplasma com mitocôndrias/proteínas e núcleo com cromatina) mostrando a lise por detergente e proteinase K, a precipitação de detritos no pellet e o DNA isolado no sobrenadante aquoso.
3. **Fase 03 (PCR - Reação em Cadeia da Polimerase):** termociclador com acompanhamento das 3 etapas térmicas (**95°C Desnaturação → 58°C Anelamento dos Primers → 72°C Extensão pela Taq Polimerase**) e amplificação exponencial ($2^n$).
4. **Fase 04 (Análise - Eletroforese em Gel):** migração elétrica do polo negativo (`-`) ao polo positivo (`+`) para separar fragmentos por tamanho.
5. **Fase 05 (Comparação e Match):** raias do gel e linhas conectoras em um mesmo sistema de coordenadas SVG para alinhar exatamente as bandas da `Amostra Coletada` e do `Perfil Alvo`.

### 5. Módulo 5: Jogos (3 atividades interativas)
1. **Jogo 01: Montagem da Fita Complementar (`MolecularPairingLab`):** pareamento de bases com grade responsiva (`grid-cols-4 sm:grid-cols-8`) que exibe os 8 alvos ao mesmo tempo na tela, destacando o alvo ativo.
2. **Jogo 02: Jogo da Memória, Conexões do Caso (`GeneticMemoryGame`):** quadro com cartas em SVG vetorial (`MemoryCardIllustrationSVG`) ilustrando purinas/pirimidinas (`A`, `T`, `C`, `G`), coleta com swab, eletroforese, heredograma mendeliano e amplificação por PCR, com marcação dos pares em amarelo ouro (`#FACC15`).
3. **Jogo 03: Quiz de Verdadeiro ou Falso (`TrueOrFalseQuizGame`):** 8 afirmações sobre DNA, Biotecnologia Vermelha, PCR, extração, eletroforese e genética forense, com correção imediata, contador de acertos seguidos (*streak*) e efeitos sonoros.

### 6. Módulo 6: Casos Solucionados (Aplicações reais)
- 5 estudos de Biotecnologia Vermelha e Genética Forense (*O Caso do Fio de Cabelo*, *Diagnóstico Precoce Neonatal*, *O Vestígio Invisível*, *Farmacogenômica na Oncologia* e *Laços de Sangue*).
- O painel do estudo aberto (`case-dossier-panel`) aparece no topo da área de leitura com rolagem suave automática e botão `FECHAR PASTA [X]`.

## Ecossistema conectado em 9 ambientes (`ecosystem-nav.js`)

O script `ecosystem-nav.js` (Web Component com Shadow DOM) conecta as páginas do projeto por meio de um dock fixo no canto inferior direito, usando paletas próprias por página (`PAGE_THEMES`):

1. `index.html`: **Portal Principal UFPA** (*Tactical Biotech*, `#FACC15`)
2. `dna.html`: **Dupla-Hélice B-DNA 3D** (*Molecular Cyan/Emerald*, `#22D3EE`), com modos **Montada** e **Explodida**, filtros por componente e inspeção por raycasting.
3. `pcr.html`: **BioForense 3D: Lab PCR** (*Lab Emerald/Cyan*, `#10B981`), bancada interativa em 5 estações (Coleta, Extração, PCR, Eletroforese e Comparação STR).
4. `banner.html`: **Banner 3D Interativo UFPA** (*Crimson Biotech*, `#E11D48`), tripé metálico articulado a 120° sobre `y = 0`, animação inicial de pareamento de bases e desenrolamento em Espiral de Arquimedes.
5. `folder.html`: **Folder 3D Sustentabilidade** (*Editorial Forest & Sage Light*, `#245526`), folheto dobrável frente e verso com controle contínuo de dobra e troca de imagens.
6. `mistery.html`: **Arquivo Confidencial** (*Noir Brass & Manila*, `#C99E32`), investigação criminal com dossiês, interrogatórios, mural de conexões e acusação final.
7. `natal.html` (e `rvore_de_natal_3d_ascii.html`): **Noite Natalina e Árvore 3D ASCII** (*Glacial Night & Starlight Gold*, `#38BDF8` / `#FACC15`), cena natalina 2D sensível ao vento com Easter Egg de 5 toques na estrela para abrir a **Árvore de Natal 3D Volumétrica ASCII (`FELIZ NATAL 2026`)**.
8. `qeop.html`: **DNA Forense 3D: Mistérios Genéticos** (*Espectroscopia UV-Violeta*, `#C084FC`), 9 casos periciais (STR autossômico, cromossomos X/Y, DNA felino e mtDNA de 12 bases), bloco de rascunho, cena 3D reativa e síntese sonora procedural.
9. `dna-snake.html`: **DNA Snake: Síntese de Fita** (*Blush Bio-Lab Light*, `#DB2777`), jogo arcade de síntese de fita 5′→3′ com coleta de nucleotídeos (`A`, `T`, `C`, `G`), bônus de pareamento complementar, síntese sonora procedural, sequência genética exportável e controles por teclado ou toque.

## Estrutura de arquivos

```text
ev/
├── .github/
│   └── workflows/
│       └── ci.yml               # Validação automática de sintaxe JS e links relativos
├── .editorconfig                # Padrão de codificação (UTF-8, LF e indentação)
├── .gitattributes               # Normalização de quebras de linha e binários para Git
├── .gitignore                   # Exclusão de arquivos locais, logs, pasta np/ e skills externas
├── .nojekyll                    # Compatibilidade direta com GitHub Pages (sem Jekyll)
├── index.html                   # Portal principal autocontido (6 módulos + SVG memory cards)
├── referencias.html             # Página de referências bibliográficas e fontes científicas
├── src/
│   └── App.jsx                  # Código-fonte modular React sincronizado com o index.html
├── ecosystem-nav.js             # Navegação universal Shadow DOM (dock fixo + temas por página)
├── dna.html                     # Visualizador 3D B-DNA (modos Montada e Explodida)
├── pcr.html                     # Laboratório Forense 3D em 5 estações
├── laborat_rio_virtual_3d_replica_o_do_dna.html            # Laboratório virtual 3D de replicação do DNA
├── simula_o_interativa_de_pcr_rea_o_em_cadeia_da_polimerase.html # Simulação interativa de PCR
├── simulador_de_laborat_rio_de_biologia_molecular.html     # Simulador de laboratório de biologia molecular
├── banner.html                  # Banner Roll-Up 3D UFPA com tripé e introdução de DNA
├── folder.html                  # Folder 3D dobrável frente e verso
├── mistery.html                 # Jogo Noir Arquivo Confidencial (+ mistery-*.js)
├── qeop.html                    # Jogo DNA Forense 3D: Mistérios Genéticos (STR, X/Y, mtDNA + Three.js)
├── dna-snake.html               # Jogo Arcade DNA Snake: Síntese de Fita 5′→3′ (A-T / C-G)
├── natal.html                   # Vila Natalina 2D ASCII + Modo 3D 2026 (Easter Egg na estrela)
├── rvore_de_natal_3d_ascii.html # Experiência standalone da Árvore 3D ASCII integrada ao ecossistema
├── np/                          # Arquivos locais/apoio não versionados (docs de design, PDFs e QR codes)
└── README.md                    # Documentação do projeto
```

## Como executar

### Opção 1: Diretamente no navegador
Abra o arquivo `index.html` com um clique duplo em qualquer navegador moderno (Chrome, Edge, Firefox ou Safari).

### Opção 2: Servidor HTTP local
```bash
npx serve .
# ou
python -m http.server 8000
```

### Opção 3: Publicação no GitHub Pages
1. Envie o repositório para o GitHub na branch `main`.
2. Em **Settings → Pages**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
3. O arquivo `.nojekyll` permite servir todas as páginas e assets estáticos diretamente.

## Equipe e créditos acadêmicos

Projeto de Extensão Universitária desenvolvido por discentes do curso de **Biotecnologia** da **UFPA / ICB / FABIOTEC**:

* Hanna Gabrielle Tavares Favacho
* Jéssica Larissa Valle de Souza
* Julliany Christinny Girard Carneiro
* Kayllane Cristine Bezerra Carvalho
* Maria Kailane da Silva de Souza
* Richard Wesley da Silva Barbosa

<div align="center">
  <sub>Extensão Biotecnologia Vermelha // UFPA • ICB • FABIOTEC — Belém, Pará</sub>
</div>
