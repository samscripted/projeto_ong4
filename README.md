# 🌱 ONG Esperança Viva

Projeto final da disciplina de Desenvolvimento Web — **Entrega IV: Versionamento, Acessibilidade e Deploy**.  
O objetivo é demonstrar práticas profissionais de versionamento com Git/GitHub, aplicar acessibilidade conforme WCAG 2.1 e preparar o projeto para ambiente de produção.

---

## 🎯 Objetivos da Entrega

- Consolidar o projeto com **GitFlow** e versionamento semântico;
- Garantir **Acessibilidade WCAG 2.1 Nível AA**;
- Otimizar código e imagens para **deploy em produção**.

---

## ⚙️ Tecnologias Utilizadas

- **HTML5 Semântico**
- **CSS3 (Grid, Flexbox, Responsividade)**
- **JavaScript (DOM, Eventos, localStorage)**
- **Git e GitHub (Controle de versão)**
- **Ferramentas de Otimização**
  - Minificação de CSS e JS
  - Compressão de imagens

---

## 🧭 Estrutura Semântica e Acessibilidade

- Navegação por **teclado (tab, enter, esc)** em todos os elementos interativos.  
- Uso de tags semânticas (`<header>`, `<main>`, `<section>`, `<nav>`, `<footer>`).  
- Contraste mínimo de **4.5:1** garantido via variáveis CSS.  
- **Modo alto contraste** e **modo escuro** alternáveis com um clique.  
- Atributos ARIA e `alt` em todas as imagens para suporte a leitores de tela.  
- Foco visível em todos os elementos navegáveis.

---

## 🧩 Funcionalidades Principais

| Funcionalidade | Descrição |
|----------------|------------|
| **SPA (Single Page Application)** | Carregamento dinâmico das seções sem recarregar a página. |
| **Validação de Formulário** | Mensagens visuais de erro/sucesso e armazenamento local. |
| **Modo Escuro e Alto Contraste** | Alternância com persistência via `localStorage`. |
| **Menu Responsivo** | Menu hambúrguer para dispositivos móveis. |
| **Feedbacks visuais** | Alerts e toasts de interação do usuário. |

---

## ♿ Modo Acessível

- Botão dedicado para **Ativar Alto Contraste**.  
- Botão para **Ativar Modo Escuro**.  
- Foco visível personalizado (`outline` azul).  
- Texto ajustável conforme tamanho do viewport.

---

## 🧠 Estratégia de Versionamento (GitFlow)

- **Branch principal:** `main` (versão estável)  
- **Branch de desenvolvimento:** `develop`  
- **Branches de features:** `feature/[nome-da-funcionalidade]`  
- **Branches de correção:** `hotfix/[descrição]`

### 🏷️ Versionamento Semântico
Seguindo o padrão **MAJOR.MINOR.PATCH**, por exemplo:
v1.0.0 → Entrega I (HTML)
v2.0.0 → Entrega II (CSS)
v3.0.0 → Entrega III (JavaScript)
v4.0.0 → Entrega IV (Acessibilidade + Deploy)

---

## 🚀 Deploy

O projeto foi otimizado para produção com:
- HTML, CSS e JS **minificados**;
- Imagens comprimidas (TinyPNG);
- Hospedagem via **GitHub Pages**.

🔗 **Acesse o projeto publicado:**  
👉 [https://seuusuario.github.io/projeto_ong4](https://seuusuario.github.io/projeto_ong4)

---

## 🧾 Histórico de Commits e Issues

- Commits seguindo padrão semântico:
  - `feat:` → nova funcionalidade  
  - `fix:` → correção de bug  
  - `style:` → ajustes de estilo  
  - `docs:` → atualização de documentação  
- Issues abertas para cada etapa da entrega.  
- Pull requests documentados no fluxo GitFlow.

---

## 👨‍💻 Autor

Desenvolvido por **Samuel David**  
📅 Entrega IV — ONG Esperança Viva  
📘 Disciplina: *Desenvolvimento Web – Front-End*
