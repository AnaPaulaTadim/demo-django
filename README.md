# Projeto Django

**Nome:** Ana Paula dos Santos Tadim  
**Matrícula:** 23.2.4115  
**Curso:** Ciência da Computação  
**Disciplina:** BCC481 — Programação Web

## Sobre o projeto

Projeto desenvolvido durante as atividades da disciplina BCC481 — Programação Web, utilizando Django, Tailwind CSS, SQLite e Docker.

## Roteiros desenvolvidos

### Roteiro 1 e 2 — Construindo um site com Django

Desenvolvimento de uma aplicação web utilizando Django, com templates, Tailwind CSS, painel administrativo e cadastro de mensagens.

![Tela inicial](https://github.com/user-attachments/assets/bbcd9156-6fa1-4720-b969-a53575b8b7af)

### Roteiro 3 — Criando modelos e relacionamento com Django

Neste roteiro, foi criado o modelo `Categoria` e estabelecido um relacionamento com o modelo `Mensagem` por meio de uma chave estrangeira (`ForeignKey`).

Também foram realizadas as seguintes atividades:

- Cadastro e gerenciamento de categorias pelo painel administrativo do Django.
- Associação de categorias às mensagens.
- Exibição das categorias na página inicial utilizando templates Django.
- Teste do relacionamento entre os modelos.

#### Cadastro de categorias

![Cadastro de categorias](docs/cadastrar-categorias.png)

#### Exibição da categoria no template

![Exibição da categoria no template](docs/exibir-categoria-template.png)

### Roteiro 4 — Criando modelos e relacionamento muitos-para-muitos com Django

Neste roteiro, foi criado o modelo `Tag` e estabelecido um relacionamento muitos-para-muitos (`ManyToManyField`) com o modelo `Mensagem`.

Também foram realizadas as seguintes atividades:

- Cadastro e gerenciamento de tags pelo painel administrativo do Django.
- Associação de várias tags a uma mensagem.
- Configuração do campo de seleção de tags no painel administrativo.
- Exibição das tags na página inicial utilizando templates Django.
- Teste dos relacionamentos direto e inverso pelo Django Shell.

#### Cadastro de tags pelo painel administrativo

![Adicionando tag](<docs/adicionando tag.png>)

#### Exibição das tags no site

![Tags no site](<docs/tag site.png>)

### Roteiro 5 — Formulário HTML e o ciclo CRUD com Django

Neste roteiro, foi implementado o **C (Create)** do ciclo CRUD: qualquer visitante pode publicar uma mensagem com tags direto pela página, sem precisar do painel administrativo.

Também foram realizadas as seguintes atividades:

- Criação do formulário `MensagemForm` com `ModelForm` (`home/forms.py`).
- Criação da view `nova_mensagem`, que trata os métodos GET (exibe o formulário) e POST (valida e salva).
- Conversão do texto digitado em tags com `slugify` e `get_or_create`, criando tags novas automaticamente e reaproveitando as existentes.
- Nova rota `/nova/` e template `nova.html` com proteção `{% csrf_token %}`.
- Aplicação do padrão Post/Redirect/Get e aviso de sucesso com o framework de `messages`.
- Botão **+ Nova mensagem** na página inicial.

#### Tela 1 — Página inicial com a mensagem publicada pelo formulário

![Tela 1](<docs/tela 1.png>)

#### Tela 2 — Formulário de publicação de mensagem

![Tela 2](<docs/tela 2.png>)

#### Tela 3 — Página inicial com o botão "+ Nova mensagem"

![Tela 3](<docs/tela 3.png>)

### Roteiro 6 — Editar e remover: finalizando o ciclo CRUD com Django

Neste roteiro, foram implementados o **U (Update)** e o **D (Delete)**, completando o ciclo CRUD direto pela página, sem usar o painel administrativo.

Testes realizados:

- **Create / Read:** criação da mensagem "SEGUNDO TESTE" pelo formulário, exibida na lista com categoria, tags e os novos links **editar** e **remover**.
- **Update:** o formulário de edição abre já preenchido com os dados atuais, inclusive as tags. Após alterar o título e trocar a tag, a lista mostra a mensagem atualizada.
- **Delete:** ao clicar em **remover**, é exibida uma página de confirmação. Em **Cancelar**, nada é apagado; em **Sim, remover**, a mensagem é excluída via POST.
- **Casos de borda:** acessar um id inexistente (ex.: `/mensagens/9999/editar/`) exibe a página 404, e salvar a edição com o título em branco mostra o erro de validação sem alterar a mensagem.

#### Lista de mensagens com os links editar e remover

![Teste](docs/teste.png)

#### Editando uma mensagem

![Editando](docs/editando.png)

#### Título atualizado

![Título atualizado](<docs/Título Atualizado.png>)

#### Confirmação de remoção

![Removendo](docs/removendo.png)