ver  https://www.markdownguide.org/basic-syntax/

# Tutorial de Markdown #



# Introdução #

Markdown é útil para:

* documentação de programas em linha (como docstrings do Python)
* para criar páginas da web simples rapidamente
* para documentos autónomos como sejam páginas em wikis

Vejamos como estruturar um documento

Listas
======

Existem 2 tipos de listas (itemizadas/marcadores ou numeradas).


Listas - itemizadas
-------------------

Listas com marcadores:

- Este é o item 1

- Este é o item 2

- ...

Notas:

- Os marcadores são "-", "*" ou "+".
    + Podendo haver vários níveis

- Uma linha em branco é necessária antes do primeiro item e depois do último, mas é opcional entre os itens.


Listas - enumeradas
-------------------

 Exemplos:

Númeração árabe

1. Este é o item 1

2. Este é o item 2

Enúmeração  com letras (minúsculas)

1. Este é o item 1

1. Este é o item 2.

Níveis:

1. Este é o item 1

1. Este é o item 2

    1. Este é o subitem 1

    1. Este é o subitem 2




## Marcação "inline" ##

A marcação embutida permite que palavras e frases dentro do texto tenham estilos de caracteres (como itálico e negrito) e funcionalidade (como hiperlinks).

- *ênfase - Normalmente representado como itálico*.

- **forte ênfase - Normalmente representado como negrito.**

- ``literal inline`` - Normalmente processado como texto monoespaçado. Os espaços devem ser preservados, mas as quebras de linha não.

- [Um hiperlink ](http://docutils.sf.net/)

- Strikethrough com 2 tils ~~Scratch this.~~

## Código ##

Para incluir um bloco de código inline fazendo `print(x)` ou um bloco 

>    from random import randint
>
>    faces = ["cara", "coroa"]
>    for lancamento in range(10):
>        idx = randint(0, 1)
>        print(f"Lancamento {lancamento}: {faces[idx]}")



Mas também podemos especificar a linguagem de programação para uma melhor visualização

``` python

    from random import randint

    faces = ["cara", "coroa"]
    for lancamento in range(10):
        idx = randint(0, 1)
        print(f"Lancamento {lancamento}: {faces[idx]}")
```


# Estrutura #

Um documento em geral tem um título e possívelmente um sub-titulo. Depois, será seccionado usando capítulos, secções e subsecções.

``` 
# H1
## H2
### H3
#### H4
##### H5
###### H6

Alternatively, for H1 and H2, an underline-ish style:

Alt-H1
======

Alt-H2
------
```


etc. Veja os tutoriais para mais detalhes.