# LOTUS MIND Desktop • Motor Estatístico para Lotofácil

Aplicativo desktop para Windows desenvolvido por **Osmair Luis Pereira** (**RIAMSO Tecnologia**), reunindo análise estatística em tempo real, geração estratégica de jogos, bolão inteligente, conferidor automático e auditoria pós-sorteio.

---

## Principais Funcionalidades

- **Análise em tempo real:** selecione suas 15 dezenas e visualize imediatamente o score, equilíbrio por faixas, pares e ímpares, soma, moldura, repetidas do último sorteio e simulação contra todo o histórico oficial.
- **Motor Estatístico e Base 20:** identifica os números mais frequentes, os 3 fixos principais, os 2 azarões e os 5 grupos ABCDE, gerando 15 combinações ranqueadas.
- **Análise Paralela e Aprendizado Contínuo:** audita cada concurso após o sorteio, identifica pontos cegos do motor e gera as opções aprendidas `APR1` e `APR2`.
- **Bolão Inteligente:** cria variações diversificadas entre o seu jogo e o melhor jogo do motor, prontas para imprimir, salvar em TXT ou PDF e compartilhar no WhatsApp.
- **Conferidor Automático:** compara seu jogo, favoritos, bolão e jogos do motor de uma só vez contra qualquer concurso ou resultado digitado na hora.
- **Assistente Lotus:** balão flutuante interativo com sugestões de equilíbrio e atalho direto para a análise do último concurso.
- **Modo Desktop e Licenciamento:** avaliação completa de 7 dias na primeira abertura e vínculo único por equipamento (HWID), com modo gratuito permanente para *Meu Jogo da Sorte* e *Estatística do melhor jogo para hoje*.

---

## Como Rodar em Desenvolvimento

### 1. Instalar dependências

```powershell
npm install
cd backend
npm install
cd ..\frontend
npm install
cd ..
```

### 2. Iniciar o aplicativo desktop (Electron + Vite + Backend integrado)

```powershell
npm run dev
```

### 3. Gerar o instalador `.exe` para Windows

```powershell
npm run dist
```

Os arquivos de instalação (NSIS e versão portátil) serão gerados na pasta `dist-electron/`.

---

## Estrutura do Projeto

```text
lotus-mind-desktop/
├── electron/          # Processo principal e preload do Electron (janela, HWID, dados locais)
├── backend/           # Servidor Express embutido e sincronização oficial da Lotofácil
├── frontend/          # Interface React + Vite, motor estatístico, bolão e conferidor
├── data/              # Base histórica inicial (bd-loto.json)
└── package.json       # Scripts de execução e build do instalador Windows
```

---

## Contato e Suporte

- **Desenvolvedor:** Osmair Luis Pereira • RIAMSO Tecnologia
- **E-mail:** [osmairprogramador@gmail.com](mailto:osmairprogramador@gmail.com)

> ⚠️ *Esta aplicação é um auxílio técnico baseado em estatística histórica. Não há garantia de acertos.*
