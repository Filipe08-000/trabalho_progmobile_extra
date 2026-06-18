# 🛒 Minha Lista de Compras com Autenticação Nativa (SQLite)

Este é um aplicativo Android nativo desenvolvido em **Kotlin** para a matéria de **Programação Web**, sob a orientação do **Professor Paulo Augusto Melo**. O projeto consiste em uma lista de compras inteligente que conta com um sistema completo de gerenciamento de itens e controle de acesso via autenticação de usuários, utilizando o banco de dados local **SQLite**.

## 👤 Desenvolvedor
* **Aluno:** Filipe Ferreira
* **Professor Orientador:** Paulo Augusto Melo
* **Disciplina:** Programação Web

---

## 🚀 Funcionalidades (O que o App faz?)

### 🔐 1. CRUD de Usuários (Segurança e Controle)
* **Criar (Create):** Cadastro de novos usuários diretamente na tela de login com validação de credenciais duplicadas.
* **Ler (Read):** Validação de login segura consultando os dados em tempo real no SQLite.
* **Atualizar (Update):** Opção interna (acessível pelo menu de engrenagem `⚙️`) para alteração da senha do usuário logado.
* **Deletar (Delete):** Opção de exclusão definitiva da conta do usuário com retorno automático à tela de login.

### 📝 2. CRUD de Itens da Lista
* **Criar (Create):** Inserção rápida de novos produtos na lista de compras.
* **Ler (Read):** Exibição dinâmica de todos os itens cadastrados através de um `ListView` e filtragem em tempo real com **Barra de Pesquisa**.
* **Atualizar (Update):** Clique rápido sobre o item abre uma caixa de diálogo (`AlertDialog`) permitindo a edição do nome.
* **Deletar (Delete):** Clique longo sobre o item abre uma confirmação com ícone customizado (`🗑️`) para exclusão do produto.

---

## 🛠️ Tecnologias Utilizadas
* **Linguagem:** Kotlin
* **IDE:** Android Studio (Hedgehog ou superior)
* **Banco de Dados:** SQLite nativo (`SQLiteOpenHelper`)
* **Layout:** XML Dinâmico (Componentes nativos como `LinearLayout`, `RelativeLayout` e `PopupMenu`)

---

## 🏁 Como Rodar o Projeto na Sua Máquina

Siga o passo a passo abaixo para baixar, configurar e executar o aplicativo:

### 1. Pré-requisitos (Instalação das Ferramentas)
1. Faça o download e instale o **Android Studio** pelo site oficial: [developer.android.com/studio](https://developer.android.com/studio)
2. Durante a instalação, mantenha as opções padrões marcadas para instalar o **SDK do Android** e o **Emulador**.

### 2. Baixando o Projeto
Você pode clonar o repositório ou baixar o arquivo ZIP:
* **Via terminal/git:**
  ```bash
  (https://github.com/SEU_USUARIO/MinhaListadeCompras.git)](https://github.com/Filipe08-000/trabalho_progmobile_extra.git)
