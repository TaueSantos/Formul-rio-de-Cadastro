# 📝 Formulário de Cadastro com Design Glassmorphism (UX/UI Otimizado)

## 1. Introdução ao Projeto

Este projeto apresenta um formulário de cadastro de usuário implementado em HTML e CSS, destacando-se pela aplicação do moderno estilo **Glassmorphism**. O objetivo principal foi criar uma interface visualmente atraente e, ao mesmo tempo, garantir a **alta usabilidade (UX)** e legibilidade dos elementos em um contexto de fundo complexo.

O design atual utiliza uma paleta de cores frias (Azul/Roxo) sobre um cenário urbano desfocado, proporcionando uma experiência imersiva e profissional.

---

## 2. Estrutura e Tecnologias

O projeto adota uma estrutura modular e limpa para facilitar a manutenção:

| Arquivo/Tecnologia | Finalidade |
| :--- | :--- |
| `index.html` | Estrutura semântica do formulário e ligação com o CSS. |
| `style.css` | Definições de estilo, layout Flexbox e aplicação de efeitos avançados. |
| **HTML5 / CSS3** | Fundamentos de marcação e estilização. |
| **UX/UI Design** | Aplicação de técnicas para melhorar o contraste e a clareza visual. |

### Pré-requisito de Imagem

Para a correta renderização do fundo, é necessário que o arquivo de imagem referenciado na regra `body::before` (dentro de `style.css`) esteja acessível no caminho especificado.

---

## 3. Detalhes da Implementação CSS

### 3.1. Efeito de Fundo e Glassmorphism

O efeito visual central é construído utilizando CSS avançado:

* **Fundo Desfocado:** Uma imagem de cenário é aplicada via pseudo-elemento (`body::before`), fixada na viewport e desfocada (`filter: blur(5px)`).
* **Overlay de Cor:** Um gradiente (`linear-gradient`) é mesclado com a imagem de fundo através de `background-blend-mode: multiply` para obter o tom de cor roxo/azul desejado.
* **Contraste do Formulário:** O contêiner principal (`form`) utiliza `backdrop-filter: blur(8px)` e um fundo branco altamente transparente (`rgba(255, 255, 255, 0.2)`) para dar o efeito de vidro fosco, permitindo a visibilidade do fundo sem comprometer a leitura.

### 3.2. Usabilidade e Acessibilidade Visual

Foram aplicados ajustes específicos para garantir a clareza dos dados:

* **Legibilidade:** Rótulos (`label`) e texto de entrada (`input`) são definidos em branco puro (`#ffffff`) para garantir um alto contraste sobre o fundo semi-transparente do formulário.
* **Feedback Visual:** Inputs e botões em foco utilizam a cor de destaque **Azul Ciano** (`#04b0ff`) para fornecer um feedback interativo claro ao usuário.
* **Customização de Ícones Nativos:** O ícone do calendário no campo de data (`input[type="date"]`) é forçado a ser branco (`filter: invert(1)`) para manter a uniformidade estética em diferentes navegadores.

---

## 4. Como Executar

1.  **Salve** os arquivos `index.html` e `style.css` no mesmo diretório.
2.  **Verifique** se a imagem de fundo está no caminho correto (`url(...)`) dentro do `style.css`.
3.  Abra o `index.html` em qualquer navegador web moderno.
4.  Recomendação: Utilize **Ctrl + Shift + R** (ou **Cmd + Shift + R**) para forçar o recarregamento e ignorar o cache durante o desenvolvimento.
