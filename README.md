# 🚀 Minicurso de Automação com n8n: Consulta de CEP via API

Bem-vindo(a) ao repositório do minicurso prático de automação de fluxos de dados utilizando o **n8n** e a API pública do **ViaCEP**. 

Este repositório contém todo o material didático utilizado em sala de aula (slides de suporte) e o arquivo do workflow final desenvolvido, pronto para ser importado e executado.

---

## 🛠️ O que foi construído?

Desenvolvemos um fluxo de trabalho (**workflow**) totalmente automatizado e baseado em eventos:

```text
[Formulário Web] ➔ [Requisição HTTP GET] ➔ [Validação Lógica (IF)] ➔ [Resposta Formatada]
      (CEP)              (ViaCEP)             (Sucesso ou Erro)          (HTML / Texto)
```

1. **Gatilho (Form Trigger)**: Captura o CEP enviado pelo usuário através de um formulário web público gerado no próprio n8n.
2. **Integração (HTTP Request)**: Consulta a API pública `ViaCEP` usando o método `GET` para buscar o endereço de forma dinâmica.
3. **Decisão (IF)**: Verifica no JSON de resposta se a API retornou um erro (ex: CEP inexistente).
4. **Tratamento e Entrega (Edit Fields & Respond to Form)**: Filtra apenas as chaves necessárias (`logradouro`, `bairro`, `cidade`, `estado`) e devolve uma resposta visual limpa de volta na tela do usuário.

---

## 📂 Estrutura do Repositório

```text
📁 Nova pasta/
│
├── 📁 workflow/
│   └── 📄 Minicurso n8n - Consulta de CEP com ViaCEP.json  <-- Workflow pronto do n8n
│
├── 📁 slides/
│   ├── 📄 slides_n8n_refatorado.md                          <-- Código-fonte dos slides (Marp)
│   ├── 📄 slides_n8n_refatorado.pdf                         <-- Slides em formato PDF
│   ├── 📄 slides_n8n_refatorado.html                        <-- Slides interativos em HTML
│   └── 📁 images/                                           <-- Prints e assets visuais dos slides
└── 📄 README.md                                             <-- Guia rápido do curso (este arquivo)
```

---

## 🚀 Como Importar e Executar o Workflow no n8n

Para testar o fluxo no seu computador ou servidor, siga os passos abaixo:

### 1. Pré-requisitos
* Ter uma conta no **n8n Cloud** ou o n8n rodando localmente (via npm ou Docker).
  * *Para rodar local rápido via terminal:* `npx n8n start`

### 2. Importação
1. Abra o painel do seu n8n.
2. No menu lateral, clique em **Workflows** e depois em **Add workflow** (ou crie um em branco).
3. No canto superior direito, clique nos três pontinhos (`...`) e selecione **Import from file...**.
4. Selecione o arquivo localizado na pasta deste projeto:  
   `workflow/Minicurso n8n - Consulta de CEP com ViaCEP.json`

### 3. Ativação e Teste
1. Clique em **Listen for test event** no nó inicial (*Form Trigger*).
2. Abra a URL de teste gerada pelo formulário no seu navegador.
3. Digite um CEP (ex: `55292550`) e clique em enviar.
4. Veja o fluxo processar e retornar a resposta formatada!
5. Para deixar disponível publicamente para qualquer pessoa, lembre-se de clicar no botão **Active** (no topo superior direito).

---

## 📚 Material Didático (Slides)

Os slides explicativos com os fundamentos teóricos de **Automação**, **APIs REST**, **Protocolo HTTP** e **JSON** estão organizados na pasta `slides/`:

- Versão PDF para leitura rápida: [slides/slides_n8n_refatorado.pdf](file:///c:/Users/GenildoBurgosBarros/Downloads/Nova%20pasta/slides/slides_n8n_refatorado.pdf)
- Versão HTML para apresentar no navegador: [slides/slides_n8n_refatorado.html](file:///c:/Users/GenildoBurgosBarros/Downloads/Nova%20pasta/slides/slides_n8n_refatorado.html)

---

*Ministrado por **Genildo Burgos Barros** · Universidade Federal do Agreste de Pernambuco (UFAPE)*
