---
marp: true
theme: default
paginate: true
footer: "UNIVERSIDADE FEDERAL DO AGRESTE DE PERNAMBUCO"
size: 16:9
backgroundColor: #FFFFFF
color: #393C47
style: |
  @import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;500;600;700;800&family=Plus+Jakarta+Sans:wght@300;400;500;600;700;800&display=swap');

  :root {
    --color-bg: #FFFFFF;
    --color-text: #393C47;
    --color-accent: #972E3F; /* Vinho UFAPE */
    --color-accent2: #B3672D; /* Dourado/Ocre UFAPE */
    --color-muted: #6B7280;
    --color-card: #F8F9FA;
    --color-border: #E2E8F0;
    --color-dark: #393C47;
  }

  section {
    background-color: var(--color-bg);
    color: var(--color-text);
    font-family: 'Plus Jakarta Sans', system-ui, -apple-system, sans-serif;
    font-size: 1.25rem;
    padding: 50px 70px 85px 70px;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
  }

  /* Footer and Page Numbering style */
  footer {
    position: absolute;
    bottom: 35px;
    left: 70px;
    right: 70px;
    border-top: 1px solid var(--color-border);
    padding-top: 10px;
    font-size: 0.65rem;
    color: var(--color-muted);
    font-weight: 500;
    font-family: 'Outfit', sans-serif;
    letter-spacing: 0.5px;
    text-transform: uppercase;
    background: transparent;
  }

  section::after {
    position: absolute;
    bottom: 35px;
    right: 70px;
    padding-top: 10px;
    font-size: 0.65rem;
    color: var(--color-muted);
    font-family: 'Outfit', sans-serif;
    font-weight: 500;
  }

  /* Slide classes */
  section.lead {
    background-color: var(--color-dark);
    color: #FFFFFF;
    justify-content: center;
    align-items: center;
    text-align: center;
  }

  section.lead h1 {
    color: #FFFFFF;
    font-size: 3.5rem;
    margin-bottom: 10px;
  }

  section.lead h2 {
    color: var(--color-accent2);
    font-size: 1.8rem;
    border-bottom: none;
    margin-bottom: 20px;
    padding: 0;
  }

  section.lead p {
    color: #E2E8F0;
  }

  section.lead strong {
    color: #FFFFFF;
  }

  h1 {
    color: var(--color-accent);
    font-family: 'Outfit', system-ui, -apple-system, sans-serif;
    font-size: 2.8rem;
    margin-top: 0;
    margin-bottom: 10px;
  }

  h2 {
    color: var(--color-accent2);
    font-family: 'Outfit', system-ui, -apple-system, sans-serif;
    font-size: 2.2rem;
    border-bottom: 3px solid var(--color-accent);
    padding-bottom: 6px;
    margin-top: 0;
    margin-bottom: 20px;
  }

  h3 {
    color: var(--color-accent);
    font-family: 'Outfit', system-ui, -apple-system, sans-serif;
    font-size: 1.5rem;
    margin-top: 0;
    margin-bottom: 10px;
  }

  p, li {
    line-height: 1.5;
  }

  strong {
    color: var(--color-accent);
  }

  ul, ol {
    padding-left: 1.2em;
    margin-bottom: 15px;
  }

  ul li, ol li {
    margin-bottom: 6px;
  }

  code {
    background: #F3F4F6;
    color: var(--color-accent);
    border-radius: 4px;
    padding: 2px 6px;
    font-size: 0.9em;
    font-family: 'Courier New', Courier, monospace;
    font-weight: 600;
  }

  section pre {
    background: #282c34 !important;
    border-left: 5px solid var(--color-accent2) !important;
    padding: 14px !important;
    border-radius: 8px !important;
    font-size: 0.85rem !important;
    line-height: 1.4 !important;
    margin: 10px 0 !important;
    overflow: auto !important;
  }

  section pre code {
    background: transparent !important;
    color: #abb2bf !important;
    padding: 0 !important;
    font-weight: normal !important;
    font-family: 'Courier New', Courier, monospace !important;
  }

  /* Syntax Highlighting overrides for dark code blocks readability */
  section pre code .hljs-attr {
    color: #61afef !important; /* light blue */
  }
  section pre code .hljs-string {
    color: #98c379 !important; /* light green */
  }
  section pre code .hljs-number {
    color: #d19a66 !important; /* light orange */
  }
  section pre code .hljs-literal, section pre code .hljs-boolean {
    color: #56b6c2 !important; /* cyan */
  }
  section pre code .hljs-keyword {
    color: #c678dd !important; /* purple */
  }
  section pre code .hljs-comment {
    color: #5c6370 !important; /* dark gray */
  }
  section pre code .hljs-type, section pre code .hljs-built_in {
    color: #e5c07b !important; /* light yellow */
  }

  /* Native markdown images custom styling */
  section img {
    display: block;
    margin: 12px auto;
    max-height: 220px;
    border-radius: 8px;
    border: 1px solid var(--color-border);
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.03);
  }

  /* Compact image utility class for dense slides */
  .img-small {
    max-height: 160px !important;
    margin: 8px auto !important;
  }

  /* Grid Layouts */
  .grid-2 {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 10px;
  }

  .grid-3 {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 15px;
    margin-top: 10px;
  }

  /* Cards */
  .card {
    background: var(--color-card);
    border: 1px solid var(--color-border);
    border-left: 5px solid var(--color-accent);
    border-radius: 8px;
    padding: 15px 20px;
    margin-top: 10px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.02);
  }

  .card-gold {
    background: var(--color-card);
    border: 1px solid var(--color-border);
    border-left: 5px solid var(--color-accent2);
    border-radius: 8px;
    padding: 15px 20px;
    margin-top: 10px;
    box-shadow: 0 4px 6px rgba(0, 0, 0, 0.02);
  }

  /* Semantic boxes */
  .ideia-central {
    background: #FFF5F6;
    border: 1px solid #FAD7DC;
    border-left: 6px solid var(--color-accent);
    border-radius: 8px;
    padding: 12px 18px;
    margin: 10px 0;
  }
  .ideia-central-title {
    color: var(--color-accent);
    font-family: 'Outfit', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 4px;
  }

  .na-pratica {
    background: #F3F4F6;
    border: 1px solid var(--color-border);
    border-left: 6px solid var(--color-dark);
    border-radius: 8px;
    padding: 12px 18px;
    margin: 10px 0;
  }
  .na-pratica-title {
    color: var(--color-dark);
    font-family: 'Outfit', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 4px;
  }

  .atencao {
    background: #FFFBF2;
    border: 1px solid #FEEEDB;
    border-left: 6px solid var(--color-accent2);
    border-radius: 8px;
    padding: 12px 18px;
    margin: 10px 0;
  }
  .atencao-title {
    color: var(--color-accent2);
    font-family: 'Outfit', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 4px;
  }

  .resultado-esperado {
    background: #F4FBF7;
    border: 1px solid #E6F7ED;
    border-left: 6px solid #2D7A43;
    border-radius: 8px;
    padding: 12px 18px;
    margin: 10px 0;
  }
  .resultado-esperado-title {
    color: #2D7A43;
    font-family: 'Outfit', sans-serif;
    font-weight: 700;
    font-size: 0.9rem;
    text-transform: uppercase;
    letter-spacing: 0.5px;
    margin-bottom: 4px;
  }

  /* Placeholder class */
  .screenshot-placeholder {
    background: #F8F9FA;
    border: 2px dashed var(--color-accent2);
    border-radius: 8px;
    padding: 24px;
    text-align: center;
    color: var(--color-accent);
    font-family: 'Courier New', Courier, monospace;
    font-weight: bold;
    font-size: 0.9rem;
    margin: 12px 0;
    min-height: 100px;
    display: flex;
    justify-content: center;
    align-items: center;
  }

  /* Table styling */
  table {
    width: 100%;
    border-collapse: collapse;
    font-size: 1.1rem;
    margin-top: 15px;
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.03);
    border-radius: 8px;
    overflow: hidden;
  }
  th {
    background: var(--color-accent);
    color: #FFFFFF;
    font-weight: 700;
    font-family: 'Outfit', sans-serif;
    padding: 12px 16px;
    border: none;
    text-transform: uppercase;
    font-size: 0.95rem;
    letter-spacing: 0.5px;
  }
  td {
    padding: 12px 16px;
    border-bottom: 1px solid var(--color-border);
    color: var(--color-text);
  }
  tr:nth-child(even) {
    background: #F9FAFB;
  }
  tr:last-child td {
    border-bottom: none;
  }

  /* Helper utilities */
  .center {
    text-align: center;
  }
  .text-wine {
    color: var(--color-accent);
  }
  .text-gold {
    color: var(--color-accent2);
  }
  .muted {
    color: var(--color-muted);
    font-size: 0.95rem;
  }
  .small {
    font-size: 0.95rem;
  }

  /* Horizontal Flow Diagram */
  .flow-container {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: var(--color-card);
    border: 1px solid var(--color-border);
    border-radius: 8px;
    padding: 15px;
    margin: 10px 0;
  }
  .flow-step {
    background: #FFFFFF;
    border: 1px solid var(--color-border);
    border-top: 3px solid var(--color-accent);
    border-radius: 6px;
    padding: 8px 12px;
    text-align: center;
    flex: 1;
    margin: 0 5px;
    font-size: 0.95rem;
    box-shadow: 0 2px 4px rgba(0,0,0,0.02);
  }
  .flow-step.trigger {
    border-top: 3px solid var(--color-accent2);
  }
  .flow-arrow {
    color: var(--color-accent2);
    font-weight: bold;
    font-size: 1.2rem;
    user-select: none;
  }

---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: "" -->
<!-- SLIDE 1 - CAPA -->
![bg](images/capa.png)

---

<!-- SLIDE 2 - QR CODES DOS REPOSITÓRIOS -->
## Acesso aos Repositórios

Escaneie os QR Codes abaixo para acessar os códigos e materiais complementares:

<div class="grid-2">

<div class="card center" style="margin-top: 5px;">
<h3>Repositório do Minicurso</h3>
<img src="images/qr-code/https_github_com_genildoburgos_minicurso-n8n-ufape.png" style="max-height: 180px; margin: 8px auto;" alt="GitHub Minicurso">
<div class="muted small">github.com/genildoburgos/minicurso-n8n-ufape</div>
</div>

<div class="card-gold center" style="margin-top: 5px;">
<h3>Repositório Oficial do n8n</h3>
<img src="images/qr-code/https_github_com_n8n-io_n8n.png" style="max-height: 180px; margin: 8px auto;" alt="GitHub n8n">
<div class="muted small">github.com/n8n-io/n8n</div>
</div>

</div>

---

<!-- SLIDE 3 - APRESENTAÇÃO E BOAS-VINDAS -->
## Apresentação e Boas-Vindas

<div class="grid-2">

<div class="card">
<h3>Quem sou eu?</h3>

<strong>Genildo Burgos Barros</strong>
<ul>
  <li><strong>Automation Analyst</strong> · Integrações de sistemas e otimização de fluxos.</li>
  <li><strong>Backend Engineer</strong> · Node.js, NestJS e Spring Boot.</li>
  <li><strong>Frontend Engineer</strong> · Next.js e React.</li>
  <li><strong>Cloud</strong> · AWS (Amazon Web Services).</li>
</ul>

</div>

<div class="card-gold">
<h3>Bem-vindos ao Minicurso!</h3>

<ul>
  <li><strong>Duração:</strong> 2 horas.</li>
  <li><strong>Abordagem:</strong> 100% prática e orientada a resultados.</li>
  <li><strong>Meta:</strong> Construir um workflow operacional que consulta uma API e responde ao vivo.</li>
</ul>

</div>

</div>

<div class="na-pratica">
  <div class="na-pratica-title">Na Prática</div>
  Sinta-se à vontade para perguntar e tirar suas dúvidas a qualquer momento do minicurso!
</div>

---

<!-- SLIDE 3 - OBJETIVO DO MINICURSO -->
## Objetivo do Minicurso

Ao final deste minicurso, você terá total capacidade de:

<div class="grid-3">

<div class="card">
<h3>1. Automatizar</h3>
Entender a essência da automação baseada em eventos (triggers) e ações estruturadas.
</div>

<div class="card">
<h3>2. Dominar APIs</h3>
Aprender o papel das APIs REST, do método HTTP GET e da estrutura de dados JSON.
</div>

<div class="card">
<h3>3. Construir</h3>
Montar no n8n um fluxo completo que consome dados da API ViaCEP em tempo real.
</div>

</div>

<div class="ideia-central">
  <div class="ideia-central-title">Ideia Central</div>
  Não usaremos códigos complexos de infraestrutura. Vamos focar na lógica de integração e fluxo de dados.
</div>

---

<!-- SLIDE 4 - ROTEIRO DAS 2 HORAS -->
## Roteiro das 2 Horas

A nossa jornada prática está organizada nos seguintes blocos:

| Bloco | Conteúdo Programático | Tempo Estimado |
| :---: | :--- | :---: |
| **1** | Automação e Contexto (Conceitos Iniciais) | 20 min |
| **2** | Introdução ao n8n: conceitos e interface | 20 min |
| **3** | Fundamentos de APIs, Protocolo HTTP e JSON | 25 min |
| **Pausa** | Intervalo Rápido / Networking | 05 min |
| **4** | Prática Guiada: Desenvolvimento do workflow ViaCEP | 40 min |
| **5** | Desafio Final, Boas Práticas e Encerramento | 10 min |

---

<!-- SLIDE 5 - CONCEITO DE AUTOMAÇÃO -->
## O que é Automação?

> **Automação** é o uso de sistemas e tecnologias para realizar tarefas repetitivas de forma sistemática e sem necessidade de intervenção humana manual.

<div class="grid-2">

<div class="card">
<h3>Benefícios imediatos</h3>
<ul>
  <li><strong>Economia de tempo</strong>: Libera humanos para tarefas criativas.</li>
  <li><strong>Redução de falhas</strong>: Computadores executam tarefas exatamente como instruídos.</li>
  <li><strong>Consistência</strong>: Fluxos de dados sempre padronizados.</li>
</ul>
</div>

<div class="card-gold">
<h3>Como funciona?</h3>
Sistemas diferentes conversam entre si usando a internet. Quando um evento acontece no <strong>Sistema A</strong>, ele envia comandos ou dados que disparam uma ação no <strong>Sistema B</strong>.
</div>

</div>

<div class="ideia-central">
  <div class="ideia-central-title">Ideia Central</div>
  Automação não é sobre programar tudo do zero, mas sim criar pontes inteligentes entre softwares existentes.
</div>

---

<!-- SLIDE 6 - EXEMPLOS DO MUNDO REAL -->
## Exemplos do Mundo Real

Conectar gatilhos (triggers) a ações automáticas é a chave do sucesso.

<div class="grid-2">

<div class="card">
<h3>Exemplo 1: Compras online</h3>

<ul>
  <li><strong>Gatilho</strong>: Cliente finaliza compra no site.</li>
  <li><strong>Ações Automáticas</strong>:
    <ol>
      <li>Emite Nota Fiscal eletrônica.</li>
      <li>Envia e-mail de confirmação ao cliente.</li>
      <li>Envia alerta no Slack do time de estoque.</li>
    </ol>
  </li>
</ul>

</div>

<div class="card-gold">
<h3>Exemplo 2: Captura de Leads</h3>

<ul>
  <li><strong>Gatilho</strong>: Formulário de contato preenchido.</li>
  <li><strong>Ações Automáticas</strong>:
    <ol>
      <li>Registra os dados no CRM de vendas.</li>
      <li>Adiciona o e-mail à lista do Mailchimp.</li>
      <li>Envia mensagem de agendamento.</li>
    </ol>
  </li>
</ul>

</div>

</div>

<div class="na-pratica">
  <div class="na-pratica-title">Nosso Cenário de Hoje</div>
  <strong>Gatilho</strong>: CEP enviado via formulário ➔ <strong>Ação</strong>: Buscar endereço na API e devolver formatado.
</div>

---

<!-- SLIDE 7 - O QUE É N8N -->
## O que é o n8n?

O n8n é uma plataforma de integração de dados de código aberto (**open-source**) baseada em fluxo visual.

<div class="grid-2">

<div>
<ul>
  <li><strong>Sem Barreiras (Visual):</strong> Design moderno estilo <em>drag-and-drop</em> para desenhar processos.</li>
  <li><strong>Altamente Integrável:</strong> Centenas de nós prontos para serviços populares (Google Drive, Slack, GitHub, etc.).</li>
  <li><strong>Foco Técnico:</strong> Permite manipulação detalhada de dados usando JavaScript padrão se necessário.</li>
  <li><strong>Hospedagem Livre:</strong> Pode rodar localmente (self-hosted) ou na nuvem.</li>
</ul>
</div>

<div>

<div class="card" style="margin-top: 0; background: #FFFFFF; display: flex; align-items: center; justify-content: center;">
  <img src="https://raw.githubusercontent.com/n8n-io/n8n/master/assets/n8n-screenshot-readme.png" style="width: 100%; border-radius: 6px; border: 1px solid #E2E8F0;" alt="n8n Canvas">
</div>

</div>

</div>

---

<!-- SLIDE 8 - CONCEITOS FUNDAMENTAIS -->
## Conceitos Fundamentais

No n8n, estruturamos soluções conectando blocos fundamentais.

<div class="grid-2">

<div class="card">
<h3>Workflow (Fluxo)</h3>
O canvas contendo todas as conexões que definem o processo automático do início ao fim.
</div>

<div class="card-gold">
<h3>Node (Nó)</h3>
Cada bloco de etapa. Executa uma tarefa específica como ler dados, enviar e-mails ou filtrar variáveis.
</div>

<div class="card">
<h3>Trigger (Gatilho)</h3>
O nó de partida do fluxo. Ele escuta eventos externos (ex. webhook, cron, novos formulários).
</div>

<div class="card-gold">
<h3>Execução (Execution)</h3>
O registro histórico de uma vez em que o fluxo rodou completo com dados específicos de entrada.
</div>

</div>

<div class="atencao">
  <div class="atencao-title">Analogia Didática</div>
  Workflow = Receita completa · Node = Cada passo da receita · Trigger = Acender o fogão.
</div>

---

<!-- SLIDE 9 - FLUXO DE DADOS NO N8N -->
## Fluxo de Dados no n8n

Como os dados se comportam e transitam dentro da plataforma?

- Cada nó recebe dados em formato **JSON** do nó anterior (**Input**).
- O nó processa ou enriquece esses dados e gera uma saída (**Output**).
- Essa saída é imediatamente enviada como entrada do nó seguinte.

<div class="flow-container">
  <div class="flow-step trigger">
    <strong>Trigger (Form)</strong><br><small>Recebe o CEP</small>
  </div>
  <div class="flow-arrow">➔</div>
  <div class="flow-step">
    <strong>Nó HTTP GET</strong><br><small>Consulta API ViaCEP</small>
  </div>
  <div class="flow-arrow">➔</div>
  <div class="flow-step">
    <strong>Nó de Lógica (IF)</strong><br><small>Valida retorno</small>
  </div>
  <div class="flow-arrow">➔</div>
  <div class="flow-step">
    <strong>Nó de Resposta</strong><br><small>Apresenta Endereço</small>
  </div>
</div>

<div class="ideia-central">
  <div class="ideia-central-title">Regra de Ouro</div>
  Tudo no n8n flui estruturado como JSON. Se você domina a leitura do JSON, domina a criação de automações.
</div>

---

<!-- SLIDE 10 - O QUE É UMA API -->
## O que é uma API?

**API** significa *Application Programming Interface* (Interface de Programação de Aplicação).

> É um conjunto de regras que permite que duas aplicações de software diferentes conversem e troquem dados de forma segura e estruturada.

<div class="grid-2">

<div class="card">
<h3>A analogia do garçom</h3>
<ul>
  <li><strong>Cliente (n8n)</strong>: Olha o menu (documentação) e faz o pedido (Requisição).</li>
  <li><strong>Garçom (API)</strong>: Leva o pedido até a cozinha (Servidor) e traz a refeição (Resposta).</li>
  <li><strong>Cozinha (Servidor)</strong>: Processa o pedido com segurança.</li>
</ul>
</div>

<div class="card-gold">
<h3>Formato de comunicação</h3>
<ul>
  <li>A <strong>Requisição (Request)</strong> e a <strong>Resposta (Response)</strong> trafegam via web.</li>
  <li>O formato de entrega mais comum do mercado moderno é o <strong>JSON</strong>.</li>
</ul>
</div>

</div>

---

<!-- SLIDE 11 - PROTOCOLO HTTP E MÉTODO GET -->
## Protocolo HTTP e Método GET

O **HTTP** (HyperText Transfer Protocol) é o protocolo padrão para transferência de dados na web.

- Cada requisição que fazemos utiliza um **método HTTP** para indicar a intenção da chamada.
- O método principal que usaremos hoje é o **GET**.

<div class="grid-2">

<div class="card">
<h3>O Método GET</h3>
<ul>
  <li><strong>Finalidade</strong>: Consultar ou obter dados.</li>
  <li><strong>Segurança</strong>: Ele é passivo. Realizar um GET apenas lê informações, <strong>nunca altera ou remove dados</strong> no servidor de destino.</li>
</ul>
</div>

<div class="card-gold">
<h3>Outros Métodos Comuns</h3>
<ul>
  <li><code>POST</code> ➔ Cria um novo registro no servidor.</li>
  <li><code>PUT</code>/<code>PATCH</code> ➔ Atualiza dados existentes.</li>
  <li><code>DELETE</code> ➔ Remove dados do servidor.</li>
</ul>
</div>

</div>

<div class="na-pratica">
  <div class="na-pratica-title">Exemplo de Requisição GET</div>
  <code>GET https://viacep.com.br/ws/55292550/json/</code> (Consulta pública sem efeitos colaterais).
</div>

---

<!-- SLIDE 12 - O QUE É JSON -->
## O que é JSON?

**JSON** (*JavaScript Object Notation*) é um formato leve de representação e troca de dados estruturados.

- Baseado em estruturas de chave e valor simples, legíveis tanto para humanos quanto para máquinas.
- Chaves são textos delimitados por aspas (`"chave"`).
- Valores podem ser textos, números, booleanos (`true`/`false`), listas (arrays) ou objetos aninhados.

```json
{
  "nome_curso": "Introdução ao n8n",
  "ministrante": "Genildo Burgos Barros",
  "ano": 2026,
  "conteudo_pratico": true,
  "assuntos": ["Marp", "n8n", "APIs", "JSON"]
}
```

---

<!-- SLIDE 13 - JSON NA PRÁTICA: SUCESSO VS. ERRO -->
## JSON na Prática: Sucesso vs. Erro

Diferenciar o tipo de retorno de uma API é essencial para evitar falhas em automações.

<div class="grid-2">

<div>
<h3>Retorno de Sucesso (CEP Válido)</h3>
A API localiza o endereço e retorna todos os campos preenchidos.

```json
{
  "cep": "55292-550",
  "logradouro": "Rua José Carneiro de Amorim",
  "bairro": "São José",
  "localidade": "Garanhuns",
  "uf": "PE",
  "ddd": "87"
}
```
</div>

<div>
<h3>Retorno de Erro (CEP não encontrado)</h3>
O ViaCEP responde com código HTTP 200, mas sinaliza a falha no corpo do JSON.

```json
{
  "erro": true
}
```
</div>

</div>

<div class="atencao">
  <div class="atencao-title">Atenção Técnica</div>
  Perceba que no caso de sucesso <strong>não</strong> existe a chave <code>"erro": true</code>. Nós validamos no n8n se a chave <code>erro</code> está presente e ativa.
</div>

---

<!-- SLIDE 14 - A API VIACEP -->
## A API ViaCEP

Usaremos a API pública do ViaCEP para realizar buscas automatizadas de endereços de forma gratuita.

<div class="card">
<h3>URL Base (Endpoint)</h3>
A estrutura de chamada exige que o CEP seja inserido de forma dinâmica no caminho (path):

`GET https://viacep.com.br/ws/{CEP}/json/`
</div>

<div class="grid-2">

<div class="card">
<h3>Vantagens</h3>
<ul>
  <li>Gratuito e público.</li>
  <li>Não necessita de chaves de autenticação (tokens).</li>
  <li>Retorno rápido e simples.</li>
</ul>
</div>

<div class="card-gold">
<h3>Campos Retornados</h3>
<ul>
  <li><code>logradouro</code> ➔ Rua, Avenida.</li>
  <li><code>bairro</code> ➔ Bairro.</li>
  <li><code>localidade</code> ➔ Cidade.</li>
  <li><code>uf</code> ➔ Estado.</li>
  <li><code>ddd</code> ➔ Código DDD.</li>
  <li><code>ibge</code> ➔ Código IBGE.</li>
</ul>
</div>

</div>

---

<!-- SLIDE 15 - PRÁTICA: O QUE VAMOS CONSTRUIR? -->
## Prática: O que vamos construir?

Desenharemos uma aplicação completa de consulta de endereços conectada.

```text
Formulário Web ➔ Captura CEP ➔ Consulta ViaCEP ➔ Valida se Existe ➔ Retorna Resposta
```

<div class="grid-2">

<div class="card">
<h3>Etapas do Desenvolvimento</h3>
<ol>
  <li><strong>Form Trigger:</strong> Criação do formulário online para entrada do CEP.</li>
  <li><strong>HTTP Request:</strong> Chamada dinâmica GET na API ViaCEP.</li>
  <li><strong>Filtro / Decisão:</strong> Validação de CEP encontrado ou inexistente.</li>
  <li><strong>Edit Fields:</strong> Preparação de variáveis do endereço.</li>
  <li><strong>Respond to Form:</strong> Exibição da resposta estruturada na tela.</li>
</ol>
</div>

<div class="resultado-esperado">
  <div class="resultado-esperado-title">Resultado Esperado</div>
  Um link funcional gerado pelo n8n que pode ser compartilhado para qualquer pessoa preencher e ver o resultado imediato!
</div>

</div>

---

<!-- SLIDE 16 - VISÃO GERAL DO WORKFLOW -->
## Visão Geral do Workflow no n8n

O mapa de nós que construiremos no Canvas do n8n para a nossa automação.

<img src="images/imagem-workflow-completo-final.png" class="img-small" alt="Workflow Completo">

<div class="grid-3">
  <div class="card-gold center"><strong>Gatilho</strong><br>Form Trigger</div>
  <div class="card center"><strong>Integração</strong><br>HTTP Request</div>
  <div class="card-gold center"><strong>Lógica & Resposta</strong><br>IF / Edit Fields / Respond</div>
</div>

---

<!-- SLIDE 17 - ETAPA 1: FORM TRIGGER -->
## Etapa 1 — Form Trigger

<div class="grid-2">
<div>

Este nó gera um formulário web pronto para preenchimento.

<ul>
  <li>No painel lateral, adicione um campo obrigatório chamado <strong>CEP</strong> (Tipo: <em>Text</em>).</li>
  <li>O n8n gerará um link público para acesso ao formulário.</li>
</ul>

<div class="na-pratica" style="margin-top: 15px;">
  <div class="na-pratica-title">Dado Gerado</div>
  Ao enviar o formulário, o dado digitado estará disponível na variável: <code>{{ $json.cep }}</code>
</div>

</div>
<div>

![Form Trigger](images/n8n-form-trigger.png)

</div>
</div>

---

<!-- SLIDE 18 - ETAPA 2: HTTP REQUEST -->
## Etapa 2 — HTTP Request

<div class="grid-2">
<div>

Responsável por fazer a ponte entre o n8n e o servidor externo da API.

<ul>
  <li>Configure o método como <strong>GET</strong>.</li>
  <li>Insira a URL combinando o endereço fixo da API com o valor dinâmico obtido no formulário:
    <div style="margin-top: 5px;"><code>https://viacep.com.br/ws/{{ $json.cep }}/json/</code></div>
  </li>
</ul>

<div class="atencao" style="margin-top: 15px;">
  <div class="atencao-title">Importante</div>
  Lembre-se de renomear o nó para <code>Consulta ViaCEP</code> para manter a organização do fluxo.
</div>

</div>
<div>

![HTTP Request](images/https-request.png)

</div>
</div>

---

<!-- SLIDE 19 - ETAPA 3: LEITURA DO JSON NO N8N -->
## Etapa 3 — Leitura do JSON no n8n

No n8n v1+, extraímos dados do nó anterior usando expressões envelopadas por chaves duplas: `{{ $json.campo }}`.

<div class="grid-2">

<div class="card">
<h3>Expressões de Localização</h3>
<ul>
  <li><strong>CEP</strong>: <code>{{ $json.cep }}</code></li>
  <li><strong>Logradouro</strong>: <code>{{ $json.logradouro }}</code></li>
  <li><strong>Bairro</strong>: <code>{{ $json.bairro }}</code></li>
</ul>
</div>

<div class="card-gold">
<h3>Expressões Complementares</h3>
<ul>
  <li><strong>Cidade</strong>: <code>{{ $json.localidade }}</code></li>
  <li><strong>Estado (UF)</strong>: <code>{{ $json.uf }}</code></li>
  <li><strong>DDD da Região</strong>: <code>{{ $json.ddd }}</code></li>
  <li><strong>Código IBGE</strong>: <code>{{ $json.ibge }}</code></li>
</ul>
</div>

</div>

<div class="na-pratica">
  <div class="na-pratica-title">Dica Prática</div>
  Você não precisa decorar a escrita! Basta abrir a aba lateral "Schema" ou "JSON" no n8n e arrastar o campo desejado diretamente para o painel de configuração do nó.
</div>

---

<!-- SLIDE 20 - ETAPA 4: VALIDAÇÃO COM IF -->
## Etapa 4 — Validação com IF

<div class="grid-2">
<div>

Para evitar erros visuais, precisamos verificar se a resposta da API contém falha.

<ul>
  <li>Adicione o nó <strong>IF</strong> logo após a chamada HTTP.</li>
  <li>Configure uma condição do tipo <strong>Boolean</strong>:
    <ul>
      <li><strong>Valor 1:</strong> <code>{{ $json.erro }}</code></li>
      <li><strong>Operação:</strong> <em>is true</em></li>
    </ul>
  </li>
  <li><strong>Fluxos de Saída:</strong>
    <ul>
      <li><strong>Caminho TRUE (Erro):</strong> Segue para exibir mensagem "CEP não encontrado".</li>
      <li><strong>Caminho FALSE (Sucesso):</strong> Segue para extrair dados válidos do endereço.</li>
    </ul>
  </li>
</ul>

</div>
<div>

![Configuração do Nó IF](images/imagem-if.png)

</div>
</div>

---

<!-- SLIDE 21 - ETAPA 5: RESPOSTA FORMATADA -->
## Etapa 5 — Resposta Formatada

<div class="grid-2">
<div>

Exibindo o resultado final de volta para o navegador do usuário que iniciou o fluxo.

<ul>
  <li><strong>Nó Edit Fields:</strong> Limpa variáveis desnecessárias e agrupa apenas os campos do endereço.</li>
  <li><strong>Nó Respond to Form:</strong> Devolve a resposta final em formato HTML ou Texto simples.</li>
</ul>

<div class="na-pratica" style="margin-top: 15px;">
  <div class="na-pratica-title">Exemplo de Resposta</div>
  <code style="font-size: 0.85em; display: block; word-break: break-all;">Endereço formatado: {{ $json.logradouro }}, {{ $json.bairro }} - {{ $json.localidade }}/{{ $json.uf }}</code>
</div>

</div>
<div>

![Endereço Encontrado](images/resposta-final.png)

</div>
</div>

---

<!-- SLIDE 22 - CHECKLIST DE BOAS PRÁTICAS -->
## Checklist de Boas Práticas

Dicas de ouro para projetar fluxos escaláveis e limpos no n8n.

<div class="grid-2">

<div class="card">
<h3>Organização Visual</h3>
<ul>
  <li>Renomeie todos os nós com ações claras (ex. <code>Consulta ViaCEP</code>).</li>
  <li>Use post-its virtuais (notes) para descrever a lógica de cada bloco.</li>
  <li>Organize as linhas para evitar cruzamento caótico de conexões.</li>
</ul>
</div>

<div class="card-gold">
<h3>Tratamento de Dados</h3>
<ul>
  <li>Sempre simule fluxos com dados errados para ver se o fluxo quebra.</li>
  <li>Verifique se os nomes das chaves JSON estão escritos corretamente (case-sensitive).</li>
  <li>Use nós de lógica para validar dados nulos ou vazios.</li>
</ul>
</div>

</div>

---

<!-- SLIDE 23 - DESAFIO: EVOLUA O WORKFLOW -->
## Desafio: Evolua o workflow

Pratique o que aprendeu adicionando novas funcionalidades à aplicação.

<div class="atencao">
  <div class="atencao-title">Desafio Prático</div>
  Altere o workflow construído em sala e tente implementar as seguintes melhorias:
</div>

1. **Validar CEP vazio:** Não faça a requisição se o CEP estiver em branco no formulário.
2. **Tratamento de Entrada:** Use expressões JavaScript para remover traços (`-`) e pontos (`.`) do CEP antes de enviar para a API ViaCEP.
3. **Personalização da Resposta:** Crie uma mensagem contendo o DDD da região (Ex: *DDD associado: (87)*).
4. **Testes Unitários:** Execute com pelo menos 3 entradas diferentes (um CEP real, um CEP inexistente e um CEP vazio) e valide as execuções.
5. **Portabilidade:** Exporte o workflow final como arquivo JSON.

---

<!-- SLIDE 24 - PRÓXIMOS PASSOS -->
## Próximos Passos na Automação

Onde buscar conhecimento para evoluir no ecossistema n8n.

<div class="grid-3">

<div class="card">
<h3>1. Fórum e Comunidade</h3>
O fórum oficial do n8n possui milhares de soluções para dúvidas comuns de integração e código.
</div>

<div class="card">
<h3>2. Banco de Dados</h3>
Conecte o seu workflow para salvar consultas diretamente em planilhas do Google ou bancos PostgreSQL.
</div>

<div class="card">
<h3>3. Mensageria</h3>
Aprenda a enviar alertas do fluxo processado para o WhatsApp, Telegram ou e-mails corporativos.
</div>

</div>

<div class="ideia-central">
  <div class="ideia-central-title">Onde estudar?</div>
  Documentação oficial: <strong>docs.n8n.io</strong> · Tutoriais e templates prontos no hub oficial.
</div>

---

<!-- _class: lead -->
<!-- _paginate: false -->
<!-- _footer: "" -->
<!-- SLIDE 26 - ENCERRAMENTO -->
![bg](images/final-slides-duvidas-obrigado.png)
