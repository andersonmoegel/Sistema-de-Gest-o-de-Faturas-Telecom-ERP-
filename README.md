# 📊 Sistema de Gestão de Faturas Telecom (Python)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=flat&logo=sqlite&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

Aplicação desktop desenvolvida em Python para automação do registro e controle de faturas de operadoras de telecomunicações.

O sistema realiza:

- 📄 Leitura automática de PDFs de faturas
- 🧠 Extração inteligente de dados
- 🗃 Armazenamento estruturado em banco SQLite
- 📊 Consulta com filtros avançados
- ✏️ Edição e exclusão de registros
- 📅 Controle de vencimentos
- 💰 Cálculo automático de valores totais

A interface gráfica foi construída utilizando CustomTkinter, com layout inspirado em sistemas corporativos ERP.

## 🧩 Arquitetura do Sistema

O projeto possui quatro componentes principais:

```
Aplicação
│
├── Interface gráfica (CustomTkinter)
│
├── Motor de Extração de PDFs
│
├── Banco de dados SQLite
│
└── Módulo de consulta e edição
```

Fluxo operacional:

```
PDF da Fatura
      ↓
Extração Inteligente
      ↓
Validação de dados
      ↓
Registro no Banco SQLite
      ↓
Consulta / Filtros / Edição
```

## ⚙️ Tecnologias Utilizadas

| Tecnologia | Função |
|---|---|
| Python | Linguagem principal |
| CustomTkinter | Interface gráfica moderna |
| Tkinter | Componentes nativos |
| SQLite | Banco de dados local |
| Pandas | Manipulação de dados |
| PDFPlumber | Extração de texto de PDFs |
| tkcalendar | Seleção de datas |
| Regex (re) | Processamento de texto |

## 📦 Dependências

Instale as bibliotecas necessárias:

```
pip install customtkinter pdfplumber pandas tkcalendar
```

Bibliotecas padrão utilizadas: `os`, `re`, `sqlite3`, `datetime`, `tkinter`

## 🗄 Estrutura do Banco de Dados

O sistema utiliza SQLite local. Arquivo gerado automaticamente: `telecom_shared.db`

Tabela principal: `faturas`

| Campo | Tipo | Descrição |
|---|---|---|
| id | INTEGER | Identificador único |
| empresa | TEXT | Código da empresa |
| operadora | TEXT | Nome da operadora |
| mes_ano | TEXT | Referência da fatura |
| valor | REAL | Valor da fatura |
| vencimento | TEXT | Data de vencimento |
| data_envio | TEXT | Data de registro no sistema |
| ritm | TEXT | Número de chamado |
| nf_servico | TEXT | Indica se possui NF |
| usuario | TEXT | Usuário responsável pelo lançamento |

## 🤖 Motor de Extração Inteligente

O sistema possui um módulo de leitura automática de PDFs utilizando `pdfplumber`.

A função principal é `extrair_inteligente(caminho_arquivo)`, que identifica automaticamente: operadora, empresa (via CNPJ), valor da fatura e data de vencimento.

### 🧠 Estratégias de Extração

**1️⃣ Identificação da Operadora**

O sistema verifica o nome do arquivo (ex.: `CLARO_FATURA.pdf`, `TIM_123456.pdf`, `VIVO_JANEIRO.pdf`), comparando com a lista:

```
OPERADORAS = [
    ALGAR, ATHENA, BITWAVE, BRDIGITAL,
    CLARO, EMBRATEL, FENIX, GNET,
    GWM, INVISTA, MUNDIVOX, NORTE TELECOM,
    OI, ORANGE, SIM FIBRA, TIM,
    UNIFIQUE, VIVO
]
```

**2️⃣ Identificação da Empresa via CNPJ**

O sistema busca CNPJs dentro do PDF usando regex:

```
\d{2}\.?\d{3}\.?\d{3}/?\d{4}-?\d{2}
```

Depois cruza com o mapa:

```
MAPA_CNPJ = {
    "12345678000123": "1001",
    ...
}
```

Convertendo o CNPJ em código da empresa.

**3️⃣ Captura do Valor da Fatura**

O sistema busca valores próximos a palavras-chave: TOTAL A PAGAR, VALOR TOTAL, TOTAL DESTA FATURA, VALOR LÍQUIDO.

Regex usada:

```
(\d{1,3}(?:\.\d{3})*,\d{2})
```

Caso não encontre, captura todos os valores do início do PDF e seleciona o maior valor encontrado.

**4️⃣ Captura de Data de Vencimento**

Busca datas no formato `dd/mm/aaaa` com a regex `\d{2}/\d{2}/\d{4}`, filtrando apenas datas válidas entre 2024 e 2030.

## 🖥 Interface do Sistema

A aplicação possui 3 módulos principais.

**1️⃣ Tela Principal** — importar PDF da fatura, conferir dados extraídos, inserir RITM, marcar presença de NF e salvar registro.

Fluxo: selecionar PDF → auto extração → revisão manual → salvar registro.

**2️⃣ Painel de Consulta** — tela de controle com filtros por empresa, operadora, mês, ano e número de RITM. A tabela exibe: empresa, operadora, referência, valor, vencimento, envio, NF, RITM, status e usuário.

### 🚦 Indicadores de Status

| Status | Condição |
|---|---|
| 🟢 NO PRAZO | vencimento ≥ hoje |
| 🔴 VENCIDO | vencimento < hoje |

**✏️ Tela de Edição** — ao clicar duas vezes em um registro, abre a tela de gerenciamento, permitindo alterar empresa, operadora, valor, vencimento, RITM, atualizar presença de NF, e também excluir o registro.

## 📂 Estrutura de Arquivos Recomendada

```
telecom-faturas/
│
├── app.py
├── telecom_shared.db
├── README.md
└── requirements.txt
```

## ▶️ Como Executar o Sistema

**1️⃣ Clone o repositório**

```
git clone https://github.com/andersonmoegel/Sistema-de-Gestao-de-Faturas-Telecom-ERP.git
```

**2️⃣ Instale dependências**

```
pip install -r requirements.txt
```

**3️⃣ Execute o sistema**

```
python app.py
```

## 🔐 Controle de Usuário

O sistema registra automaticamente o usuário da máquina:

```python
USUARIO_MAQUINA = os.getlogin()
```

Este valor é armazenado no campo `usuario`.

## 📈 Possíveis Melhorias Futuras

- Dashboard financeiro
- Gráficos de custos por operadora
- Exportação para Excel
- Importação em lote de PDFs
- Integração com ServiceNow (RITM)
- OCR para PDFs escaneados
- Versão executável (.exe)
- Banco de dados corporativo (PostgreSQL)

## 📄 Licença

Este projeto pode ser utilizado para fins corporativos e educacionais.
