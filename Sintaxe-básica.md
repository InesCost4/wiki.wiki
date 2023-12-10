# A sintaxe básica do Markdown

isto vai fazer um título de nível 1...

## título de nível 2

usando dois # criamos um título de nível 2

### título de nível 3

até um máximo de nível 5 (utilizando ######)

## Parágrafos

uma linha
outra linha
uma terceira linha


uma quarta linha, separada com uma linha embranco das anteriores

## Listas

As listas são criadas utilizando +, -, *

* item 1
* item 2
+ item 3
- item 4


Na prática utilizam-se símbolos diferentes para níveis diferentes

* item 1
  + subitem 1.1
  + subitem 1.2
    + subsubitem 1.2.1
  + subitem 1.3
+ item 2

### listas numeradas

1. batatas
2. cebolas
3. alfaces

1. polvo
1. choco
1. lulas

para criar subnível

1. item 1

   1. item 1.1
   2. item 1.2
2. item 2


## Realces

_itálico_ pode ser obtido metendo a palavra/frase pretendida entre um _ no inicio e outro _ no fim, utilizando um * no inicio e outro * no fim. _isto é itálico_. e *isto também*

**negrito** isto aparece a **negrito** porque está com dois ** no inicio e outros dois ** no fim

~~texto rasurado~~ está rasurado portem dois ~~ no inicio e outros dois ~~ no fim

``texto de espaçamento fixo`` onsegue-se metendo dois `` no inicio dois `` no fim 

## Links

Para criar links

* Link para um site: [Github](https://github.com) 
* Link para um secção na mesma página: [voltar para o inicio](#a-sintaxe-basica-do-markdown)
* Link para um ficheiro no repositório: [README](../blob/main/README.md)  
* Link para outra página do wiki: [página da sintaxe estendida](Sintaxe-Estendida)

Utilizando links de referência:

[github]: http://github.com
[google]: http://google.com
[ualg]: http://ualg.pt

Podem utilizar o [site do Google][google] para obter informação sobre a [UALG][ualg] e o [github].

##Imagens 

Inserir uma imagem é como um link, mas procedido de um ponto de exclamação !

![markdown](http://seekicon.com/free-icon-download/markdown_4.png)

## Código

Para inserir código numa linha mete-se o código entre `print("HELLO WORLD")`...

Para inserir blocos de código mete-se entre ``` (três)

```python
if __name__ == '__main__':
    print("Hello World!")
```

##Citação de texto

para "citar" um texto deve-se iniciar a linha com >

> era uma vez...
> uma turma de TI
> que queria um intervalo
>
> deixei uma linha em branco 
> antes desta

---




