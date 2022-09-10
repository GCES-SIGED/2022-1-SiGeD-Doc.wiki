# Proposta - Giovanna

Esta proposta aprimora a leitura do código no repositório [2022-1-SiGeD-Sectors](https://github.com/GCES-SIGED/2022-1-SiGeD-Sectors), nos arquivos [src/Controllers/SectorController.js](https://github.com/GCES-SIGED/2022-1-SiGeD-Sectors/pull/4/files#diff-42fa11a2652ab59d85ce455735dc7fc7666be4b535ac1a1417f6171ccfdbddc1), [src/Utils/validate.js](https://github.com/GCES-SIGED/2022-1-SiGeD-Sectors/pull/4/files#diff-11882b262bc592759d86c7ab84128be199d23e525ce5aa6819c89416368efc79) e no [src/Utils/error.js](https://github.com/GCES-SIGED/2022-1-SiGeD-Sectors/pull/4/files#diff-8494682833b71f9b0effc9aa06803a549c1174afe135370a3b4668c012e75268). Foram feitas em pequenas etapas para não alterar a funcionalidade e apenas a leitura, cada uma dessas etapas foram repetidas conforme a necessidade. 

Se necessário pode-se utilizar da branch [clean-code/giovanna](https://github.com/GCES-SIGED/2022-1-SiGeD-Sectors/pull/4/files) para visualizar os arquivos alterados. 

## 1. 

Em parâmetros não utilizadas, mas necessários foi adicionado o '_', para indicar que não são usadas

### Antes 
```const sectorGet = async (req, res) => {```

### Depois
```const sectorGet = async (_req, res) => {```

## 2. 

Para o tratamento de exceções foi retirado a mensagem padrão e adicionado o erro.

### Antes 
```
catch {
    return res.status(400).json({ err: 'Invalid ID' });
  }
```

### Depois
```
catch (error) {
    if (error.name == "CastError") {
        return res.status(400).json({ err: "Invalid ID" });
    }
    return res.status(400).json({ err: error });
}
```

## 3. 

Em vez de atribuir valores à coleção no momento que é enviada como argumento para `create`, foi estruturado todas as variáveis para melhorar o entendimento do código. 

### Antes 
```
const newSector = await Sector.create({
      name,
      description,
      createdAt: moment.utc(moment.tz('America/Sao_Paulo').format('YYYY-MM-DDTHH:mm:ss')).toDate(),
      updatedAt: moment.utc(moment.tz('America/Sao_Paulo').format('YYYY-MM-DDTHH:mm:ss')).toDate(),
      status: 'ativado',
});
```

### Depois
```
const dateNow = moment.utc(moment.tz('America/Sao_Paulo').format('YYYY-MM-DDTHH:mm:ss')).toDate(); 
const status = 'ativado'
const sectorInfo = {
      name: name,
      description: description,
      createdAt: dateNow,
      updatedAt: dateNow,
      status: status,
} 
const newSector = await Sector.create(sectorInfo);
```

## 4. 

A função usada para validar nomes e descrições de setores foi renomeado de `validate` para `validateNameDescription`.  

## 5. 

Essa função foi refatorada, para em vez de retornar uma lista de achado lançar um `AggregateError`.
### Antes 
```
const validate = (name, description) => {
  const errors = [];

  if (!name) {
    errors.push('invalid name');
  }

  if (!description) {
    errors.push('invalid description');
  }

  return errors;
};

module.exports = { validate };
```

### Depois
#### Arquivo `validate.js` 
```
const { newError, throwAggregateError } = require('./error');

function validateNameDescription(name, description) {
  const errors = [];
  if (!name) {
    errors.push(newError('invalid name'));
  }

  if (!description) {
    errors.push(newError('invalid description'));
  }

  if (errors.length) {
    throwAggregateError(errors, 'ValidationError');
  }

};

module.exports = { validateNameDescription };
```

#### Arquivo `error.js`
```
function newError(name) {
    return new Error(name);
}

function throwAggregateError(errors, message) {
    throw new AggregateError(errors, message);
}

module.exports = { newError, throwAggregateError };
```