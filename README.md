# JavaScript Puro + Web Services + API IBGE

Consome o web service de localidades do IBGE e lista os estados brasileiros usando apenas JavaScript.

🔗 **Link:** https://api-ibge-estados-js.netlify.app/

## O que faz

Ao abrir a página, faz uma requisição GET à API do IBGE e mostra o nome e a sigla de cada estado em ordem alfabética.

## API utilizada

```
GET https://servicodados.ibge.gov.br/api/v1/localidades/estados?orderBy=nome
```

Documentação: [API de Localidades do IBGE](https://servicodados.ibge.gov.br/api/docs/localidades)

## Tecnologias

- HTML5
- JavaScript (ES6): `fetch`, Promises, `createElement`
