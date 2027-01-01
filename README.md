# Empréstimo de livros

Exercício de orientação a objetos em Java: um programa de terminal para organizar livros, amigos e empréstimos. Feito na disciplina de Desenvolvimento de Sistemas Orientados a Objetos da UFSC, em 2017.

## Organização

| Pacote | Conteúdo |
|---|---|
| `entidades` | `Livro`, `Pessoa` e `Amigo`, que herda de `Pessoa` |
| `controladores` | Regras de cada cadastro |
| `telas` | Menus em modo texto |

## Situação

As classes e os menus estão prontos. As operações de emprestar, devolver e consultar a situação de um livro ficaram só com a assinatura, em `ControladorDeEmprestimo`.

## Como executar

Com o JDK 8 ou mais novo:

```bash
mkdir -p out
find src -name '*.java' > fontes.txt
javac -encoding UTF-8 -d out @fontes.txt
java -cp out controladores.ControladorPrincipal
```
