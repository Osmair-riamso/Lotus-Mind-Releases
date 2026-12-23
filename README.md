<div align="center">

<img src="docs/logo.jpg" alt="LOTUS MIND — RIAMSO Tecnologia" width="420" />

# 🍀 LOTUS MIND Desktop

**Análise Estatística Inteligente, Simulação Histórica e Geração Estratégica para Lotofácil**

Desenvolvido por **Osmair Luis Pereira** • **RIAMSO Tecnologia**  
*Transformando ideias em soluções.*

`Windows & Linux` • `Electron + React + Node.js` • `Verificação SHA-256` • `Software Proprietário`

[📥 Baixar Última Versão](../../releases) • [📸 Ver Interface](#-conheça-a-interface) • [🔐 Segurança e SHA-256](#-segurança-privacidade-e-integridade) • [💬 Suporte / Issues](../../issues)

</div>

---

> ℹ️ **Sobre este repositório:** O **LOTUS MIND** é um software comercial de **código fechado (proprietário)**. Este repositório público (`Lotus-Mind-Releases`) é utilizado exclusivamente para a distribuição oficial dos instaladores, notas de versão, hashes de verificação e atualizações automáticas via **GitHub Releases**.

> ⚠️ **Aviso Legal:** O **LOTUS MIND** não é um jogo, não realiza apostas e não possui vínculo com a Caixa Econômica Federal. Trata-se de uma ferramenta desktop para análise estatística, simulação histórica e conferência automática de resultados da Lotofácil.

---

## 📸 Conheça a Interface

| Visão Geral & Último Sorteio | Painel de Estatísticas |
| :---: | :---: |
| <img src="docs/tela-principal.png" alt="Tela Principal do LOTUS MIND" width="100%" /> | <img src="docs/estatisticas.png" alt="Estatísticas do LOTUS MIND" width="100%" /> |

<div align="center">

| Resumo do Motor Estatístico & Base 20 |
| :---: |
| <img src="docs/resumo-motor.png" alt="Resumo do Motor Estatístico e Base 20" width="85%" /> |

</div>

---

## ✨ Recursos e Metodologia

* **📊 Simulação Histórica Completa (11 a 15 acertos):** avalia o seu jogo ou a melhor combinação gerada pelo motor contra toda a base histórica de concursos, exibindo quantidade e frequência de acertos.
* **🧠 Motor Estatístico & Base 20 (Grupos ABCDE):** seleciona as 20 dezenas mais fortes do recorte analisado e organiza combinações fatoradas entre os grupos A, B, C, D e E, combinadas de forma determinística com dezenas fixas.
* **⚖️ Score Estrutural & Filtros:** analisa equilíbrio entre pares e ímpares, distribuição nas 5 faixas (`01–05` até `21–25`), sequências máximas consecutivas, dezenas mais quentes (`3 mais`) e azarões (`2 menos`).
* **👥 Gerador de Bolão Inteligente:** cria variações sem repetição a partir do Melhor Jogo e do Meu Jogo, com exportação pronta para **TXT** e **impressão/PDF**.
* **🔄 Sincronização da Base:** atualização automática dos concursos recentes com armazenamento local (`bd-loto.json`) e suporte a importação manual de arquivo JSON.
* **🚀 Atualização Automática:** verificação de novas versões diretamente via GitHub Releases.

---

## 🔐 Segurança, Privacidade e Integridade

Transparência técnica para quem instala o aplicativo no Windows ou Linux:

* **Verificação por Hash (`SHA-256`):** os releases Linux acompanham o arquivo `SHA256SUMS-linux.txt` para conferência de integridade antes da execução:
  ```bash
  sha256sum -c SHA256SUMS-linux.txt
  ```
* **Isolamento de Segredos:** credenciais de pagamento, banco de dados e chave privada de assinatura (`Ed25519`) ficam exclusivamente no servidor de licenças externo. O aplicativo desktop contém apenas a chave pública de validação.
* **Proteção de Build:** os binários de produção contam com ofuscação de código e strings, além de DevTools desativado em ambiente de produção.
* **Dados Locais:** o histórico de concursos e jogos salvos permanecem armazenados localmente na máquina do usuário.

---

## 📥 Download e Instalação

👉 **[Acesse a página de Releases para baixar a versão mais recente](../../releases)**

### 🐧 Linux (`.AppImage` e `.deb`)

* **Qualquer distribuição (`.AppImage`):**
  ```bash
  chmod +x "Lotus Mind-*.AppImage"
  ./"Lotus Mind-*.AppImage"
  ```
  *Dicas para Linux:*
  * No **Ubuntu 22.04+** sem `libfuse2`, execute com `--appimage-extract-and-run`.
  * Caso queira inspecionar o conteúdo do pacote antes de rodar, use `--appimage-extract`.

* **Ubuntu / Debian / Linux Mint (`.deb`):**
  ```bash
  sudo apt install ./lotus-mind-desktop_*_amd64.deb
  ```

### 🪟 Windows (`.exe`)

1. Na seção **Assets** do último Release, baixe o instalador `Lotus Mind Setup *.exe` (ou a versão portátil).
2. **Sobre o aviso do Windows SmartScreen:** o executável ainda não possui certificado digital comercial (EV Code Signing), por isso o Windows pode exibir a tela de proteção na primeira execução. Caso confie na origem, clique em **"Mais informações"** → **"Executar mesmo assim"**.
3. Novos usuários contam com **7 dias de teste gratuito**.

---

## 💻 Requisitos Mínimos

| Item | Windows | Linux |
| :--- | :--- | :--- |
| **Sistema** | Windows 10 ou 11 (64-bit) | Ubuntu 20.04+, Debian, Mint, Fedora ou equivalente (x64) |
| **Memória RAM** | 4 GB (recomendado 8 GB) | 4 GB (recomendado 8 GB) |
| **Armazenamento** | ~300 MB livres | ~300 MB livres |
| **Conexão** | Necessária apenas para atualizar concursos e validar licença | Necessária apenas para atualizar concursos e validar licença |

---

## 💬 Feedback, Bugs e Suporte

Encontrou algum problema de compatibilidade (Windows ou Linux), erro de exibição ou tem sugestões de melhoria?

* **Reportar problema técnico:** abra uma **[Issue](../../issues)** informando seu sistema operacional, versão do app e passos para reproduzir.
* **Desenvolvedor:** Osmair Luis Pereira — **RIAMSO Tecnologia**
