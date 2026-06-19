# Agenda de Contatos

Aplicação de linha de comando em Python para gerenciar contatos: adicionar, listar, editar, favoritar e remover.

Desenvolvido como Desafio 01 da formação Python da [Rocketseat](https://www.rocketseat.com.br/), aplicando estruturas de dados, funções, controle de fluxo e formatação de saída no terminal.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## Funcionalidades

- Adicionar contato (nome, telefone, email)
- Listar todos os contatos
- Editar contato existente
- Marcar/desmarcar contato como favorito
- Listar apenas favoritos
- Apagar contato

---

## Como executar

Requer Python 3.x.

```bash
git clone https://github.com/igorland1/agenda-contatos.git
cd agenda-contatos
python projeto.py
```

---

## Uso

```
Aplicativo Agenda de Contatos

1 - Adicionar contato
2 - Listar contatos
3 - Editar contato
4 - Favoritar contato
5 - Remover favorito
6 - Listar contatos favoritos
7 - Apagar contato
8 - Sair
```

Digite o número da opção desejada e siga as instruções no terminal.

---

## Estrutura do código

| Função                | Responsabilidade                          |
|------------------------|--------------------------------------------|
| `adicionar_contato()`  | Cadastra um novo contato                  |
| `listar_contatos()`    | Exibe todos os contatos cadastrados       |
| `editar_contato()`     | Atualiza nome, telefone ou email          |
| `favoritar_contato()`  | Marca um contato como favorito            |
| `remover_favorito()`   | Desmarca um contato favorito              |
| `listar_favoritos()`   | Exibe apenas os contatos favoritados      |
| `apagar_contato()`     | Remove um contato da agenda               |

Cores no terminal são aplicadas via códigos ANSI (classe `Cores`): roxo para títulos, amarelo para favoritos, verde para sucesso e vermelho para erros/avisos.

---

## Regras

- Cada contato possui: nome, telefone, email e status de favorito.
- É possível ter múltiplos contatos favoritos.
- Os dados são armazenados em memória — não há persistência entre execuções.
- A numeração dos contatos é gerada automaticamente pela ordem da lista.

---

## Licença

MIT — veja [LICENSE](LICENSE) para detalhes.

---

**Feito por [Igor Landi](https://github.com/igorland1)**
