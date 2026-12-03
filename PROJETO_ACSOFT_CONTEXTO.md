# PROJETO ACSOFT — CONTEXTO COMPLETO, ARQUITETURA E GUIA DE CONTINUIDADE

> **Documento de Handover para Antigravity (Pós-formatação / Migração Windows -> CachyOS)**  
> Leia este arquivo integralmente antes de fazer qualquer alteração no projeto. Ele contém toda a história, regras de negócio, segredos, arquitetura técnica, fluxo de deploy e restrições para **nunca quebrar** o que já foi construído.

---

## 1. Visão Geral da Empresa e Identidade Visual

- **Nome**: **ACsoft** — *Alternative Creative Software Studios*
  - **A**: *Alternative* ("Outro caminho, outra solução.")
  - **C**: *Creative* ("Ideias que viram código.")
  - **Soft**: *Software* (Engenharia, robustez, segurança e performance)
- **Slogan Principal**: *"Alternative thinking. Creative code. Software com jeito próprio."*
- **Slogan Secundário**: *"Alternativo por escolha. Criativo por natureza."*
- **Áreas de Atuação (4 Pilares)**:
  1. **Aplicativos Mobile (Apps)**: Android, iOS (iPhone) e iPadOS.
  2. **Ferramentas & Softwares Utilitários**: Automação, bots, dashboards e APIs.
  3. **Sites Completos (Ecossistema Web)**: Construção (PageSpeed 95+, SEO), Hospedagem (SSD NVMe, CDN, 99.9% uptime) e Segurança Cibernética (SSL/TLS, WAF anti-DDoS, backups, LGPD).
  4. **Jogos (Games Studio)**: Jogos 2D e 3D para mobile, web e PC.

### Paleta Cromática Oficial (`style.css` tokens)
- `--bg-deep`: `#2B0D1B` (Vinho profundo)
- `--bg-surface`: `#3A1526` (Vinho médio)
- `--bg-card`: `#4A1F32` (Vinho elegante)
- `--brand-rose-intense`: `#D82B67` (Rosa intenso)
- `--brand-rose-vivid`: `#FF6B9D` (Rosa vivo)
- `--brand-rose-soft`: `#F29BBE` (Rosa suave)
- `--brand-rose-light`: `#FDD3E3` (Rosa claro)
- `--brand-cream`: `#FCF3EC` (Creme quente / Texto principal)

### Ativos Visuais (`Logo ACsoft-png/`)
- **Ícone oficial (Favicon, Navbar, Avatar)**: `Logo ACsoft-png/03-icone-app.svg`
- **Demais SVGs e PNGs integrados**: `01-logo-escuro.svg`, `02-logo-claro.svg`, `04-logo-palavras.svg`, `05-banner-hero.svg`, `06-banner-altc.svg`, `07-avatar-redondo.svg`, `08-padrao.svg`, `09-card-social.svg`, `10-cards-valores.svg`, `11-paleta.svg`, `12-favicon.svg`, `Logo ACsoft.png`, `Ícone ACsoft.png`.

---

## 2. Proprietários, Contatos e Regras Secretas (NÃO QUEBRAR!)

### Contatos Oficiais
- **Telefone / WhatsApp**: `+55 74 991969827` (links `https://wa.me/5574991969827?...`)
- **E-mail**: `eukaioluccas31@gmail.com` (com botão de cópia rápida)
- **Assinatura Institucional no Rodapé**: `Criado por: ACsoft - Alternative Creative Software Studios`

### Proprietários e o Segredo Interativo
- **Exibição visível no card de Proprietários (`#foundersRevealBox` em `index.html`)**:
  - Deve mostrar os nomes completos: **`Kaio Lucas Celestino Da Silva Reis`** & **`Júlia Almeida Costa`**.
- **Cards individuais**:
  - **Júlia Almeida Costa (Júlia A.R)**
  - **Kaio Lucas Celestino Da Silva Reis (Kaio Lucas A.R)**
- **REGRA DO SEGREDO (CRÍTICA)**:
  - **NÃO** exibir nenhum banner, texto, ícone de ponteiro (`click-hint`) ou `title` avisando o usuário para clicar nos nomes. A interação deve permanecer **secreta**.
  - Quando alguém clicar nos nomes (`#btnJuliaName`, `#btnKaioName`, `.founder-trigger-inline`), o `script.js` (`initFoundersInteractive`) abre o modal `#foundersModal` e exibe o toast revelando: **`"Kaio Lucas Almeida Reis, Júlia Almeida Reis"`**.

---

## 3. Funcionalidades Implementadas (`index.html`, `style.css`, `script.js`)

1. **Detecção Automática de Dispositivo (`initDeviceDetection` em `script.js`)**:
   - Identifica `device-mobile`, `device-tablet` ou `device-desktop`.
   - Identifica `os-ios`, `os-android` ou `os-desktop`.
   - Identifica `is-touch` ou `no-touch`.
   - Calcula `--vh` dinâmico (`window.innerHeight * 0.01`) para evitar cortes da barra de endereço em navegadores mobile.
2. **Correção Definitiva de Scroll Mobile (`style.css`)**:
   - `html, body, main` possuem `overflow-x: clip !important; overflow-x: hidden !important; max-width: 100vw !important;` para garantir **downscroll 100% vertical** sem arraste lateral no celular.
   - O menu gaveta mobile (`.nav-menu`) fechado usa `visibility: hidden; pointer-events: none;` além de `transform: translateX(100%)` para não vazar para fora da viewport.
   - Botões usam `white-space: normal` e `word-break: break-word` no mobile.
   - Campos de formulário no iOS usam `font-size: 16px !important` para evitar zoom automático do Safari.
3. **Calculadora / Simulador de Projetos (`initProjectCalculator` em `script.js`)**:
   - Alterna dinamicamente o Passo 2 entre:
     - **Recursos Padrão (`#standardFeaturesGrid`)**: para App, Site e Ferramenta.
     - **Recursos de Jogos (`#gameFeaturesGrid`)**: quando **"Jogo (Game Studio)"** é selecionado, exibe opções específicas de jogos:
       - `visuais`: Visuais & Direção de Arte (2D/3D)
       - `sonoros`: Efeitos Sonoros & Trilha Original (SFX/OST)
       - `linguagem`: Linguagem & Engine (Unity, Godot, Unreal ou Web)
       - `mecanicas`: Mecânicas, Física & Level Design
       - `multiplayer`: Multiplayer, Rankings & Cloud Save
       - `plataformas`: Publicação Multiplataforma
   - Calcula prazo estimado e envia tudo formatado para o WhatsApp `+55 74 991969827`.
4. **Outros Módulos**:
   - Filtro de serviços (`initServicesFilter`), Copiador de paleta HEX (`initColorPaletteCopier`), FAQ Accordion (`initFaqAccordion`), Formulário de Contato direto para WhatsApp (`initContactForm`), Animações de Scroll (`initScrollAnimations`).
5. **Documentação Word**:
   - `gerar_documentacao.py` gera `Documentacao_ACsoft_Timeline.docx`.

---

## 4. Hospedagem, GitHub e Deploy Contínuo

- **Repositório GitHub**: `https://github.com/eukaiolucasac31/acsoft-website` (branch `main`)
- **Site Online (GitHub Pages)**: `https://eukaiolucasac31.github.io/acsoft-website/` (HTTPS ativado)
- **Último Commit Registrado antes da formatação**: `3f953e3` (`fix(mobile): bloqueia rolagem lateral, corrige menu gaveta e garante scroll 100% vertical`)

---

## 5. Como Continuar no CachyOS (Arch Linux) Após Formatar

Quando você instalar o **CachyOS** e abrir este projeto no Antigravity:

### Passo 1: Instalar Git e GitHub CLI no CachyOS
```bash
sudo pacman -Syu git github-cli
```

### Passo 2: Autenticar no GitHub
```bash
gh auth login
# Escolha: GitHub.com -> HTTPS -> Login with a web browser
gh auth setup-git
```

### Passo 3: Restaurar o Projeto (via GitHub ou Pendrive)
- **Pelo GitHub (recomendado)**:
  ```bash
  git clone https://github.com/eukaiolucasac31/acsoft-website.git
  cd acsoft-website
  ```
- **Ou pelo Backup do Pendrive**:
  Extraia o arquivo `ACSOFT_BACKUP_COMPLETO.zip` para sua pasta de projetos (ex: `~/Projetos/ACSOFT`).

### Passo 4: Como Publicar Futuras Alterações no CachyOS
No Windows havia o `publicar.bat`. No **CachyOS (Linux)**, basta rodar no terminal:
```bash
git add .
git commit -m "Sua mensagem de atualizacao"
git push
```
O **GitHub Pages** detectará o `push` na branch `main` e atualizará o site online automaticamente em ~15 a 30 segundos.

---

## 6. Regras de Ouro para o Antigravity nas Próximas Atualizações

1. **Nunca** reintroduza avisos ou dicas visuais no segredo dos fundadores (`Kaio Lucas Almeida Reis, Júlia Almeida Reis`).
2. **Nunca** remova `overflow-x: clip` / `visibility: hidden` do menu mobile no `style.css` — isso garante que o celular não tenha rolagem lateral.
3. **Sempre** mantenha a lógica condicional de `#standardFeaturesGrid` vs `#gameFeaturesGrid` ao mexer na calculadora.
4. **Sempre** valide o HTML/CSS/JS antes de fazer `git push` para não quebrar o site em produção.
