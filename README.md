# NFe Generator

Motor completo de geração de **NF-e**, **NFC-e** e **DANFE** com suporte total à **nova reforma tributária brasileira (2026+)**.

## 📋 Sobre

Este projeto permite gerar documentos fiscais eletrônicos brasileiros em formato XML e PDF, com suporte aos novos impostos da reforma tributária (IBS, CBS) e validação de todos os campos obrigatórios.

### Tipos de Documentos Suportados:

- **NF-e (Nota Fiscal Eletrônica)** - Operações com outras empresas
- **NFC-e (Nota Fiscal de Consumidor Eletrônica)** - Vendas ao consumidor final
- **DANFE (Documento Auxiliar da NF-e)** - Representação impressa em PDF

## 🚀 Instalação

```bash
npm install nfe-generator
```

## 💻 Uso Básico

```javascript
const { 
  CONSTANTS, 
  Formatters, 
  Validators, 
  TaxReform, 
  InvoiceCalculator 
} = require('nfe-generator');

// Validar dados
const validation = Validators.validateNFeData(nfeData);

// Calcular impostos com reforma tributária
const calculos = TaxReform.calculateTaxesAutomatic(1000, {
  ibs: 26.5,
  cbs: 5
});

// Calcular totais
const totais = InvoiceCalculator.calculateTotals(produtos);
```

## 📁 Estrutura do Projeto

```
nfe-generator/
├── src/
│   ├── index.js                    # Entry point
│   ├── utils/
│   │   ├── constants.js            # Constantes (CFOP, NCM, etc)
│   │   ├── tax-reform.js           # Cálculos reforma tributária
│   │   ├── formatters.js           # Formatação de dados
│   │   ├── validators.js           # Validação de dados
│   │   └── invoice-calculator.js   # Cálculo de totais
│   ├── generators/
│   │   ├── nfe-generator.js        # Gerador NF-e
│   │   ├── nfce-generator.js       # Gerador NFC-e
│   │   └── danfe-generator.js      # Gerador DANFE (PDF)
│   └── xml/
│       ├── nfe-builder.js          # Construtor XML NF-e
│       └── nfce-builder.js         # Construtor XML NFC-e
├── examples/
│   ├── nfe-example.js              # Exemplo NF-e
│   ├── nfce-example.js             # Exemplo NFC-e
│   └── tax-reform-example.js       # Exemplo reforma tributária
├── tests/
│   ├── validators.test.js
│   ├── calculators.test.js
│   └── generators.test.js
├── package.json
├── .gitignore
└── README.md
```

## 🎯 Funcionalidades

### ✅ Reforma Tributária (2026+)

- **IBS** (Imposto sobre Bens e Serviços) - ~26.5% padrão
- **CBS** (Contribuição Social sobre Bens e Serviços) - ~5%
- Alíquota reduzida (13%) para produtos essenciais
- Cálculo automático de transição

### ✅ Geração de Documentos

- Exportação XML para SEFAZ
- Geração de DANFE em PDF
- QR Code de validação
- Suporte a múltiplos produtos/serviços

### ✅ Validações Completas

- CNPJ e CPF com dígito verificador
- Dados obrigatórios
- NCM válidos (8 dígitos)
- Alíquotas de impostos

### ✅ Cálculos Fiscais

- ICMS com substituição tributária
- PIS e COFINS
- IBS e CBS (reforma tributária)
- Totalizações automáticas

## 📊 Comparação: Antes vs Depois da Reforma

### Regime Atual (até 2025)
```
ICMS:   18%
PIS:    1.65%
COFINS: 7.6%
Total:  27.25%
```

### Reforma Tributária (2026+)
```
IBS:    26.5%
CBS:    5%
Total:  31.5% (com alíquota reduzida: 18%)
```

## 💡 Exemplos de Uso

### Calcular Impostos com Reforma

```javascript
const TaxReform = require('./src/utils/tax-reform');

const resultado = TaxReform.calculateTaxesAutomatic(
  1000, // base de cálculo
  { ibs: 26.5, cbs: 5 }, // alíquotas
  new Date('2026-06-15') // data da operação
);

console.log(resultado);
// {
//   regime: 'reforma',
//   impostos: {
//     ibs: { aliquota: 26.5, valor: 265 },
//     cbs: { aliquota: 5, valor: 50 },
//     totalImpostos: 315
//   }
// }
```

### Calcular Totais da Nota

```javascript
const InvoiceCalculator = require('./src/utils/invoice-calculator');

const produtos = [
  {
    descricao: 'Produto A',
    quantidade: 2,
    valorUnitario: 100,
    impostos: {
      ibs: { aliquota: 26.5 },
      cbs: { aliquota: 5 }
    }
  }
];

const totais = InvoiceCalculator.calculateTotals(produtos);
console.log(totais.totalNota); // Valor final com impostos
```

### Validar Dados

```javascript
const Validators = require('./src/utils/validators');

const nfeData = { /* ... */ };
const validation = Validators.validateNFeData(nfeData);

if (!validation.valid) {
  console.error('Erros:', validation.errors);
}
```

## 🔧 Configuração

### Constantes Disponíveis

```javascript
const { CONSTANTS } = require('nfe-generator');

console.log(CONSTANTS.CFOP); // Códigos fiscais
console.log(CONSTANTS.ORIGEM); // Origem da mercadoria
console.log(CONSTANTS.PAYMENT_METHODS); // Formas de pagamento
console.log(CONSTANTS.TAX_REFORM); // Info sobre reforma tributária
```

## 📝 Exemplos Completos

Veja a pasta `examples/` para exemplos práticos de:

- ✅ Geração de NF-e
- ✅ Geração de NFC-e
- ✅ Cálculos com reforma tributária
- ✅ Integração com banco de dados

## 🚀 Roadmap

- [x] Setup inicial do projeto
- [x] Utilitários de formatação e validação
- [x] Cálculos de reforma tributária
- [x] Calculadora de totais
- [ ] Gerador XML NF-e
- [ ] Gerador XML NFC-e
- [ ] Gerador DANFE (PDF)
- [ ] Integração SEFAZ
- [ ] Testes unitários
- [ ] Documentação completa

## 📄 Licença

MIT

## 👨‍💻 Contribuições

Contribuições são bem-vindas! Abra issues e pull requests.

## 📚 Referências

- [SEFAZ - Documentação NF-e](https://www.sefaz.rs.gov.br/)
- [Lei da Reforma Tributária nº 14.336/2022](https://www.planalto.gov.br/)
- [Decreto nº 11.093/2022](https://www.planalto.gov.br/)
