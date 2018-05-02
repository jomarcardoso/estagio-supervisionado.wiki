## MELHORIA DE PROCESSOS
[retornar](https://github.com/jomarcardoso/estagio-supervisionado/wiki)

Depois de algum tempo no trabalho você se acostuma com alguna "hábitos" que atrasam o desenvolvimento,
mas é imperceptível o impacto quando vistos isolados.

- Erro de SCSS parar o compilador, uma solução muito usada é o "Gulp Plumber".
- Falta de cadastros no banco de dados de desenvolvimento.

# PADRÕES DE PROJETO

Aqui documentarei todos os novos padrões.

## <a name="BEM">BEM</a>
o intuito mais conhecido do Block Element Modifier (BEM) é melhorar o desempenho do navegador aplicar o CSS,
mas incluo também a vantagem de fazer o seletor ser facilmente sobrescrito. Não usaremos este como bala de prata,
combinaremos com aninhamento para assim criar seletores mais fortes, exemplo:
Então será usado BEM em todos os componentes para que cada marca possa adicionar sobre as suas características.

**SCSS do componente:**
```
.modal {
    &__container {
        width: 200px;
        height: 200px;
    }

    &__background {
        black;
    }
}
```

**SCSS da loja:** sem sobrepor, peso: 1
```
.modal {
    &__container {
        background-color: white;
    }
}
```

**SCSS da loja:** com sopreposição, peso: 2
```
.modal {
    .modal__container {
        width: 300px;
    }

    &__background {
        green;
    }
}
```


**SCSS da loja:** com modificador, peso: 3
```
.modal {
    &.modal--login {
        .modal__container {
            width: 400px;
        }

        .modalmodal__background {
            blue;
        }
    }
}
```

[retornar](https://github.com/jomarcardoso/estagio-supervisionado/wiki)