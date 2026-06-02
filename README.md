# Momento

## Nível 1: Conhecendo a Empresa

1.1 Inclua suas próprias informações no departamento de Tecnologia da empresa.<br>

```js
db.funcionarios.insertOne({
  "nome": "Ian Eduardo",
  "sobrenome": "Diaz",
  "data_nascimento": "2007-11-26",
  "data_contratacao": "2026-06-02",
  "salario": 3500,
  "departamento": "Tecnologia",
  "cargo": "Desenvolvedor",
  "escritorio": "São Paulo"
})
```

1.2 Agora que você faz parte da equipe, quantos funcionários temos ao total na empresa?<br>
R: Agora existem 24 funcionários na base da Momento.

```js
db.funcionarios.countDocuments()
```

1.3 Quantos funcionários trabalham especificamente no Departamento de Tecnologia?<br>
R: Há 5 funcionários no departamento de tecnologia.

```js
db.funcionarios.countDocuments({departamento: ObjectId('85992103f9b3e0b3b3c1fe74')})
```

1.4 Liste todos os departamentos que existem na empresa. Quantos são?<br>
R: Existem 8 departamentos na empresa.

```js
db.departamentos.countDocuments()
```

1.5 Quantos escritórios a Momento possui? Em quais países? <br>
R: A Momento possui 4 escritórios. Estão sediadas nesses países: Estados Unidos (USA), Irlanda (IRE), Inglaterra (ENG) e Equador (EQU)
```js
db.escritorios.countDocuments()
```

## Nível 4: Operações e Escritórios

4.1 Qual é o custo total de suprimentos em cada escritório? Ordene do mais caro ao mais barato.

```js
db.escritorios.aggregate([
  { $unwind: "$suprimentos" },

  {
    $group: {
      _id: "$nome",
      custoTotal: {
        $sum: {
          $multiply: [
            "$suprimentos.quantidade",
            "$suprimentos.precoUnitario"
          ]
        }
      }
    }
  },

  { $sort: { custoTotal: -1 } }
])
```

4.2 Qual escritório possui a maior quantidade de diferentes tipos de suprimentos?

```js
db.escritorios.aggregate([
  {
    $unwind: "$suprimentos"
  },
  {
    $sort: {
      "suprimentos.precoUnitario": -1
    }
  },
  {
    $limit: 1
  },
  {
    $project: {
      _id: 0,
      escritorio: "$nome",
      pais: "$pais",
      produto: "$suprimentos.produto",
      precoUnitario: "$suprimentos.precoUnitario"
    }
  }
])
```

4.3 Qual é o suprimento mais caro (considerando preço unitário) em toda a empresa?

```js
db.escritorios.aggregate([
  {
    $unwind: "$suprimentos"
  },
  {
    $sort: {
      "suprimentos.precoUnitario": -1
    }
  },
  {
    $limit: 1
  },
  {
    $project: {
      _id: 0,
      escritorio: "$nome",
      pais: "$pais",
      produto: "$suprimentos.produto",
      precoUnitario: "$suprimentos.precoUnitario"
    }
  }
])
```

4.4 Calcule o valor total do inventário de suprimentos da empresa (quantidade × preço unitário de todos os itens em todos os escritórios).

```js
db.escritorios.aggregate([
  {
    $unwind: "$suprimentos"
  },
  {
    $project: {
      valorItem: {
        $multiply: [
          "$suprimentos.quantidade",
          "$suprimentos.precoUnitario"
        ]
      }
    }
  },
  {
    $group: {
      _id: null,
      valorTotalInventario: {
        $sum: "$valorItem"
      }
    }
  }
])
```

## Nível 6: Operações de Atualização

6.1 Um novo departamento foi criado: Inovações. Ele será alocado no escritório "Wayne Offices". Adicione-o ao banco de dados.

```js
db.departamentos.find({escritorio: ObjectId('5f8b3f3f9b3e0b3b3c1e3e3e')})

db.departamentos.insertOne({
nome:'Inovação',
escritorio:ObjectId('5f8b3f3f9b3e0b3b3c1e3e3e')
})
```

6.2 O departamento de Inovações está sem funcionários. Transfira 2 funcionários do departamento de Tecnologia para Inovações.

```js
db.funcionarios.updateOne(
{nome:'Diana Lorentz'},
{$set:{departamento: ObjectId('69fb155e5db01c93f1225ee8')}}
)
```

6.3 A empresa decidiu dar um aumento de 10% para todos os funcionários do departamento de Tecnologia. Atualize os salários.

```js
db.funcionarios.updateMany(
  { departamento: ObjectId('85992103f9b3e0b3b3c1fe74') },
  { $mul: { salario: 1.1 } }
)
```

6.4 O funcionário "Bruce Ernst" foi promovido a "Senior Web Developer" e recebeu um aumento para $5.000. Atualize suas informações.

```js
db.funcionarios.updateOne(
  { nome: 'Bruce Ernst' },
  {
    $set: { cargo: 'Senior Web Developer' },
    $inc: { salario: 5000 }
  }
)
```

6.5 Adicione um novo suprimento ao escritório "Wayne Offices": 15 unidades de "Headsets" com preço unitário de $150 cada.

```js
db.escritorios.updateOne(
  { nome: 'Wayne Offices' },
  {
    $push: {
      suprimentos: {
        produto: 'Headsets',
        quantidade: 15,
        precoUnitario: 150
      }
    }
  }
)
```

6.6 Todos os funcionários contratados antes de 1990 estão aposentando. Remova-os do banco de dados (CUIDADO: execute um find antes para ver quantos serão afetados!).

```js
db.funcionarios.find({dataAdmissao:{$lte:'1990-01-01'}}).count()

db.funcionarios.find({ dataAdmissao: { $lt: '1990-01-01' } })

db.funcionarios.deleteMany({ dataAdmissao: { $lt: '1990-01-01' } })
```
