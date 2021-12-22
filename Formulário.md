# Template do formulário - Entrada

O serviço para geração do formulário foi pensado para ser de forma dinâmica, isto é, o programa reberá as instruções de um arquivo JSON para saber o que renderizar e como guardar as respostas. Esta página tem como função explicar a estrutura do arquivo JSON.


## Estrutura Geral

```json
{
  "pages": [
    {
      "pageLabel": "<MANDATORY-pageLabel>",
      "questions": {
        "<questionId>": {
          "questionLabel": "<MANDATORY-questionText>",
          "type": "<MANDATORY-type>",
          "requirements":{ // para questões condicionais
              ...
          }
          ...
        },
        ...
      }
    },
    ...
  ]
}
```

## Estruturas dos tipos de "question"

Cada questão pode ser de um dos 6 tipos: `Text`, `Scale`, `Checkbox`, `Radio`, `Select`, `Table`. Cada um desses tipos pode variar os atributos, como é possível conferir a seguir.

### Text

Os únicos campos obrigatórios são os que estão marcados como obrigatórios, o resto é opcional.
O tipo `Text` é o único que possui o campo `answerType` usado para realizar algum tipo de validação dentre as opções disponíveis.

```json
  "<questionId>": {
    "questionText": "<question-text>", // OBRIGATÓRIO
    "type": "text",                    // OBRIGATÓRIO
    "placeholder": "<place-holder>",
    "endUnit": "<unit>", 
    "answerType": "float/int/string/email/data", // PARA VALIDAÇÃO
    "constraints": {
      "minValue": "<only-for-numericals>"
      "maxValue": "<only-for-numericals>"
    }
    "variables":[
        "<only-one- variable-name>" // OBRIGATÓRIO
    ]
  }

```

#### Exemplo

```json
"city": {
    "questionLabel": "Cidade",
    "placeholder": "Ex: São Paulo",
    "type": "text",
    "answerType": "string",
    "variables": [
       "cidade"
    ]
}
```

<img src="https://drive.google.com/uc?export=view&id=1T1J9_wvxqJPx-eb0PhX6WbGa0C0xC8WW" alt="Text"/>

### Scale

Os únicos campos obrigatórios são os que estão marcados como obrigatórios, o resto é opcional.

```json
"<questionId>": {
    "questionText": "<question-text>", // OBRIGATÓRIO
    "type": "scale",                   // OBRIGATÓRIO
    "minVal": 0,    
    "maxVal": 10,   
    "step":   1     
    "variables":[
        "<only-one-variable-name>" // OBRIGATÓRIO
    ]
}
```

#### Exemplo

```json
"nutritionLevel": {
     "questionLabel": "Como você avalia sua alimentação?",
     "type": "scale",
     "minValue": 1,
     "maxValue": 10,
     "step": 1,
     "variables": [
       "avaliaAlimentacao"
     ]
}
```

<img src="https://drive.google.com/uc?export=view&id=14-ugnbZtLIcKpNwFn0zCb1d5pYFPtgjg" alt="Scale"/>

### Checkbox

Os únicos campos obrigatórios são os que estão marcados como obrigatórios, o resto é opcional.
Além disso, `Checkbox` possui a opção de configuração de `contraints` específicas como mostrado abaixo.

```json
"<questionId>": {
    "questionText": "<question-text>", // OBRIGATÓRIO
    "type": "checkbox", // OBRIGATÓRIO
    "options": {
        <id-1>: "<option-1>",
        <id-2>: "<option-2>",
        ...
        <id-n>: "<option-n>",
    }.
    "constraints": {
      "minSelect": "<min-number>"    // somente para checkbox
      "maxSelect": "<max-number>"    // somente para checkbox
    }
    "variables": [
        "<name-variable-option-1>", 
        "<name-variable-option-2>", 
        ..., 
        "<name-variable-option-n>"
    ]
}
```

#### Exemplo


```json
"diseases": {
    "questionLabel": "Assinale qual(is) doença(s) você apresenta",
    "type": "checkbox",
    "options": {
       "1": "Diabetes",
       "2": "Colesterol Alto",
       "3": "Hipertensão",
       "4": "Doenças reumatológicas",
    },
    "variables": [
        "diabetes",
        "colesterol",
        "hipertensao",
        "reumatologicas",
    ]
}
```
<img src="https://drive.google.com/uc?export=view&id=1pjJFpqrl7oyct_MYnqSdSKXiSe4OISjm" alt="Checkbox"/>


### Radio || Scale

Os únicos campos obrigatórios são os que estão marcados como obrigatórios, o resto é opcional.

```json
"<questionId>": {
    "questionText": "<question-text>", // OBRIGATÓRIO
    "type": "radio", || "type": "select", // OBRIGATÓRIO
    "options": {
        <id-1>: "<option-1>",
        <id-2>: "<option-2>",
        ...
        <id-n>: "<option-n>",
    }
    "variables": [
        "<name-variable-option-Id>",
        "<name-variable-option-Label>" 
    ]
}
```

#### Exemplo

```json
       "nutritionSituation": {
          "questionLabel": "Em relação à sua alimentação, assinale a opção que você mais se identifica:",
          "type": "radio",
          "options": {
            "1": "Não penso em mudar minha alimentação",
            "2": "Estou pensando em mudar minha alimentação, mas ainda não estou muito certo disso",
            "3": "Decidi mudar minha alimentação e só estou pensando em como fazer",
            "4": "Já estou mudando minha alimentação, mas estou com dificuldades",
            "5": "Já estou mudando minha alimentação e com sucesso"
          },
          "variables": [
            "alimentacaoID",
            "alimentacaoLabel"
          ]
        },
        "dailyMeals": {
          "questionLabel": "Em média, quantas refeições você faz por dia (incluindo café da manhã, almoço, jantar e lanches intermediários)?",
          "type": "select",
          "options": {
            "1": "1",
            "2": "2",
            "3": "3",
            "4": "4",
            "5": "5",
            "6": "6 ou mais"
          },
          "variables": [
            "quantasRefeicoesID",
            "quantasRefeicoesLabel"
          ]
        }
```

<img src="https://drive.google.com/uc?export=view&id=115bfgD8LsXZ7cf0MxuoU1T3LLrhpPy4h" alt="Select"/>

### Table
Os únicos campos obrigatórios são os que estão marcados como obrigatórios, o resto é opcional.
O tipo `Text` é o único que possui o campo **answerType** usado para realizar algum tipo de validação dentre as opções disponíveis.

```json
"<questionId>" : {
  "questionText": "<question-text>", // OBRIGATÓRIO
  "type": "table" // OBRIGATÓRIO
  "row": { // OBRIGATÓRIO
      "<rowId-1>": "<rowText-1>",
      "<rowId-2>": "<rowText-2>",
      ...
      "<rowId-m>": "<rowText-m>",
  },
  "col": { // OBRIGATÓRIO
      "<colId-1>": "<colText-1>",
      "<colId-2>": "<colText-2>",
      ...
      "<colId-n>": "<colText-m>",
  },
  "variables": [ // OBRIGATÓRIO
      "<variable-1>",
      "<variable-2>",
      ...
      "<variable-n>"
  ]
}
```

#### Exemplo

```json
        "mentalHealthFrequency": {
          "questionLabel": "Nas últimas 2 semanas, com que frequência você:",
          "type": "table",
          "row": {
            "1": "Sentiu-se nervoso, ansioso ou no limite?",
            "2": "Não conseguiu controlar ou parar de se preocupar?",
            "3": "Reduziu o seu interesse ou prazer em fazer as coisas?",
            "4": "Sentiu-se para baixo, deprimido ou sem esperanças?",
            "5": "Sentiu que sua vida tinha um propósito ou significado?",
            "6": "Procurou a sua rede (ex: amigos, família, religião, natureza, relaxamento)?"
          },
          "col": {
            "0": "nada",
            "1": "alguns dias",
            "2": "mais da metade dos dias",
            "3": "quase todo dia"
          },
          "variables": [
            "freqNervoso",
            "freqPreocupado",
            "freqInteresseReduzido",
            "freqSemEsperanca",
            "freqSemProposito",
            "freqProcurouRede"
          ]
        }
```

<img src="https://drive.google.com/uc?export=view&id=1ZDBRfO5X0DJzvBEgvtWg3XgP1ikA0tL5" alt="Table"/>


## Questões condicionais

Algumas questões podem aparecer somente dependendo da resposta de alguma outra questão e essa feature é implementada a partir 
do atributo `requirements` citado no início.

Para exemplo, consideraremos duas perguntas: "Você assiste filmes?" (Select); "Quais?" (Text). A segunda pergunta poderia
aparecer somente no caso da primeira resposta ser "Sim". Nesse caso, as configurações das questões poderiam ser:

```json
    "watchMovies": {
        "questionLabel": "Você assiste filmes?",
        "type": "select",
        "options": {
          "1": "Sim",
          "2": "Não"
        },
        "variables": [
          "watchMoviesID",
          "watchMoviesLabel"
        ]
    },
    "whichMovies": {
        "questionLabel": "Quais?",
        "type": "text",
        "requirements": {
          "watchMovies": {
            "1": "Sim"
          }
        },
        "variables": [
          "moviesList"
        ]
    }
```
