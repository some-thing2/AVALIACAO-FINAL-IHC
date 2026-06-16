# Avaliação Final – Interação Humano-Computador (IHC)

## Identificação do Estudante

* Nome: Andrey Vinicius Viana de Paiva Lima
* Matrícula: 22353663
* Curso: Análise e Desenvolvimento de Sistemas
* Data de Entrega: 17/06/2026

## Descrição Geral

Este repositório reúne as atividades desenvolvidas durante a disciplina de Interação Humano-Computador (IHC), contemplando os desafios das Unidades de Aprendizagem UA1, UA2, UA3 e UA4.

Além das atividades propostas, o repositório contém o projeto **PH StreetWear**, desenvolvido com foco em usabilidade, acessibilidade e experiência do usuário, aplicando conceitos estudados ao longo da disciplina.

---

## UA1 – Introdução à IHC e seus benefícios

### Objetivo

Aplicar conceitos de Interação Humano-Computador para melhorar a comunicação entre sistema e usuário, tornando as mensagens mais claras, intuitivas e eficientes.

### Solução Desenvolvida

Foi proposta uma melhoria na mensagem de confirmação de exclusão de usuário.

**Título:** Confirmar exclusão

**Mensagem:**

Tem certeza que deseja excluir o usuário [Nome do usuário]?

Essa ação não poderá ser desfeita.

**Botões:**

* Excluir (ação principal)
* Cancelar (ação secundária)

### Benefícios das Melhorias

* Maior clareza na comunicação;
* Redução de erros por parte do usuário;
* Aumento da confiança no sistema;
* Melhor taxa de conclusão das ações.

### Arquivos Entregues

* Introdução a IHC e seus benefícios-UA1.docx

---

## UA2 – Interface, interação e Affordance

### Objetivo

Identificar o tipo de interface mais adequado para usuários com deficiência visual, considerando princípios de acessibilidade e usabilidade.

### Solução Desenvolvida

Foi proposta uma interface orientada à fala, integrada a leitores de tela, permitindo que usuários com deficiência visual interajam com o sistema por meio de comandos de voz e feedback auditivo.

### Recursos Utilizados

* Computador ou notebook;
* Leitor de tela (NVDA ou JAWS);
* Fones de ouvido ou caixas de som;
* Microfone;
* Teclado para navegação acessível.

### Benefícios

* Maior autonomia para o usuário;
* Navegação sem dependência visual;
* Melhor acessibilidade digital;
* Experiência mais inclusiva.

### Arquivos Entregues

* Interface, interação e Affordance-UA2.docx

---

## UA3 – Storyboarding e prototipação de interfaces

### Objetivo

Aplicar técnicas de design centrado no usuário para compreender necessidades, contextos de uso e possíveis soluções tecnológicas.

### Solução Desenvolvida

Foram estudadas técnicas de IHC voltadas para compreensão do perfil do usuário, suas necessidades e dificuldades.

Foram utilizadas abordagens como:

* Personas;
* Cenários de uso;
* Storytelling;
* Storyboards;
* Jornada do usuário;
* Prototipação de baixa fidelidade.

Essas técnicas auxiliam na criação de soluções mais adequadas e acessíveis, permitindo validar ideias antes da implementação definitiva.

### Ferramentas Utilizadas

* Storyboarding;
* Storytelling;
* Personas;
* Jornada do Usuário;
* Prototipação de Baixa Fidelidade.

### Arquivos Entregues

* Storyboarding e prototipação de interfaces-UA3.docx

---

## UA4 – TypeScript

### Objetivo

Aplicar conceitos de Programação Orientada a Objetos utilizando TypeScript.

### Funcionalidades Implementadas

* Classe Produto com atributos tipados;
* Classe Venda para gerenciamento de produtos;
* Método para cálculo automático do valor total da venda;
* Instanciação de objetos e simulação de venda.

### Tecnologias Utilizadas

* TypeScript
* Programação Orientada a Objetos

### Como Executar o Projeto

#### Pré-requisitos

* Node.js instalado
* TypeScript instalado

#### Instalação

```bash
npm install
```

#### Compilação

```bash
tsc
```

### Arquivos Entregues

* TypeScript-UA4.docx

---

## Projeto Desenvolvido – PH StreetWear

### Descrição

O PH StreetWear é uma aplicação web voltada para divulgação e comercialização de produtos do segmento streetwear. O projeto foi desenvolvido aplicando conceitos de usabilidade, acessibilidade e experiência do usuário estudados na disciplina de Interação Humano-Computador.

### Tecnologias Utilizadas

* HTML5
* CSS3
* JavaScript
* Font Awesome
* VLibras
* Git
* GitHub

### Principais Funcionalidades

* Catálogo de produtos;
* Carrinho de compras dinâmico;
* Página de compra;
* Navegação entre páginas;
* Interface responsiva;
* Sistema de acessibilidade integrado.

### Recursos de Acessibilidade Implementados

#### Aumento e Redução de Fonte

Permite que o usuário ajuste o tamanho dos textos conforme sua necessidade.

**Benefícios:**

* Facilita a leitura para pessoas com baixa visão;
* Auxilia usuários idosos;
* Personaliza a experiência de uso.

#### Modo Daltônico

Modo especial para melhorar a percepção visual de usuários com deficiência na distinção de cores.

**Benefícios:**

* Melhor visualização dos elementos;
* Menor dependência exclusiva de cores;
* Navegação mais acessível.

#### Integração com VLibras

Integração com a plataforma VLibras para tradução do conteúdo para Língua Brasileira de Sinais.

**Benefícios:**

* Inclusão de usuários surdos;
* Tradução automática para Libras;
* Maior acessibilidade digital.

#### Modo Idoso

Amplia fontes, botões e espaçamentos da interface.

**Benefícios:**

* Facilita a leitura;
* Reduz erros de clique;
* Melhora a usabilidade.

#### Lupa Inteligente

Ferramenta que amplia visualmente o conteúdo da tela acompanhando o cursor.

**Benefícios:**

* Auxilia usuários com baixa visão;
* Facilita a leitura de conteúdos pequenos;
* Melhora a visualização das informações.

### Estrutura do Projeto

```text
PH-StreetWear/
│
├── index.html
├── produtos.html
├── comprar.html
├── sobrenos.html
├── documentos.html
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
└── images/
    └── arquivos de imagem
```

### Como Executar o Projeto

#### Executando no GitHub Codespaces

1. Abra o repositório no GitHub.
2. Clique em **Code → Codespaces → Create Codespace on main**.
3. Aguarde o carregamento do ambiente.
4. Abra o terminal do Codespaces e execute:

```bash
python3 -m http.server 8000
```

5. Após a execução do comando, acesse a aba **Ports** e clique na porta **8000** para abrir o projeto no navegador.

Como o sistema foi desenvolvido utilizando HTML, CSS e JavaScript, o servidor HTTP do Python é suficiente para disponibilizar a aplicação para testes e visualização.

### Principais Inovações

* Sistema de acessibilidade para baixa visão;
* Integração com Libras através do VLibras;
* Modo Daltônico;
* Modo Idoso;
* Lupa Inteligente;
* Interface responsiva;
* Carrinho de compras dinâmico em JavaScript.

---

## Considerações Finais

Durante a realização das atividades, foram adquiridos conhecimentos importantes relacionados ao desenvolvimento web, programação e acessibilidade digital. O projeto proporcionou a aplicação prática de conceitos de HTML, CSS e JavaScript, permitindo compreender melhor a estruturação de páginas, estilização de interfaces e implementação de funcionalidades interativas.

Além dos aspectos técnicos, houve aprendizado significativo sobre a importância da acessibilidade na tecnologia, por meio da implementação de recursos como aumento de fonte, modo para daltônicos, lupa para ampliação de conteúdo, suporte à Libras e modo voltado para idosos. Essas funcionalidades demonstraram como a tecnologia pode ser utilizada para promover inclusão e melhorar a experiência dos usuários.

O desenvolvimento do projeto também contribuiu para o aprimoramento de habilidades de resolução de problemas, organização de código, trabalho em equipe e gerenciamento de versões utilizando ferramentas de desenvolvimento. Dessa forma, a atividade permitiu integrar conhecimentos teóricos e práticos, resultando em uma experiência enriquecedora para a formação acadêmica e profissional.

---

## Declaração de Autoria

Declaramos que este trabalho foi desenvolvido por nós, respeitando as normas acadêmicas e de integridade estabelecidas pela instituição.

**Nome dos Estudantes:** João Pedro Faleiro e Andrey Vinicius Viana de Paiva Lima

**Data:** 17/06/2026

**Assinaturas:**

---

João Pedro Faleiro

---

Andrey Vinicius Viana de Paiva Lima
