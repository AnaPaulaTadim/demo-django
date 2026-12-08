# Projeto Django

**Nome:** Ana Paula dos Santos Tadim  
**Matrícula:** 23.2.4115  
**Curso:** Ciência da Computação  
**Disciplina:** BCC481 — Programação Web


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
