# Guia de Migração DPS - Como Criar Perguntas, Opções e Dependências

Este documento fornece instruções detalhadas sobre como criar perguntas, adicionar opções, vincular dependências e executar migrações DPS com base nas modificações da branch `CENP-28-ajuste-subscricao-alteracao-na-escrita-de-perguntas`.


# Atenção

Os PR's só são mergeados após a avaliação do time, pois as modificações são aplicadas nos ambientes rodando o script.
A string de conexão com o o banco de dados do ambiente, define qual ambiente será modificado com as alterações.

O script vai rodar na branch e no código em que está no momento. Certifique-se que as alterações que serão feitas estão corretas e todas na branch e no momento que for rodar o script.
## 📋 Índice

1. [Estrutura do Sistema DPS](#estrutura-do-sistema-dps)
2. [Como Criar Perguntas](#como-criar-perguntas)
3. [Como Adicionar Opções](#como-adicionar-opções)
4. [Como Vincular Dependências](#como-vincular-dependências)
5. [Execução de Migrações por Ambiente](#execução-de-migrações-por-ambiente)
6. [Estrutura de Arquivos](#estrutura-de-arquivos)
7. [Exemplos Práticos](#exemplos-práticos)

## 🏗️ Estrutura do Sistema DPS

O sistema DPS utiliza uma estrutura modular organizada em arquivos separados:

- **`questions.py`** - Define as perguntas do questionário
- **`options.py`** - Define as opções de resposta para cada pergunta
- **`dependencies.py`** - Define as dependências entre perguntas
- **`migrate.py`** - Script principal de migração

### Versões Disponíveis

- **DPS-3**: Versão anterior (`migrations/dps/dps-3/`)
- **DPS-4**: Versão atual (`migrations/dps/dps-4/`) - **Branch atual**

Obs: Até o momento, usar sempre a DPS-4.

## ❓ Como Criar Perguntas

### Estrutura Básica de uma Pergunta

```python
DPS_QUESTIONS = {
    "DPS-XX": {
        "text": "Texto da pergunta aqui",
        "internal_operation_type": "multiplication",  # ou "sum"
        "options": [],  # Será preenchido no arquivo options.py
        "dependencies": [],  # Será preenchido no arquivo dependencies.py
        "configuration": {},
        "step": "step-X",
        "step_title": "Título do passo",
        "category": "Categoria da pergunta",
        "questionnaire_type": "dps",
        "type": "single_choice",  # single_choice, multiple_choice, open_text, select_choice
        "exclusive_option": "X",  # Opcional: opção exclusiva
    }
}
```

### Tipos de Pergunta Disponíveis

| Tipo | Descrição | Uso |
|------|-----------|-----|
| `single_choice` | Escolha única | Radio buttons |
| `multiple_choice` | Múltipla escolha | Checkboxes |
| `open_text` | Texto livre | Campo de texto |
| `select_choice` | Seleção única | Dropdown |

### Campos Obrigatórios

- `text`: Texto da pergunta
- `internal_operation_type`: Tipo de operação interna (`multiplication` ou `sum`)
- `step`: Identificador do passo
- `step_title`: Título do passo
- `category`: Categoria da pergunta
- `questionnaire_type`: Tipo do questionário (`dps` ou `ev`)
- `type`: Tipo da pergunta

### Campos Opcionais

- `exclusive_option`: Identificador da opção exclusiva
- `configuration`: Configurações específicas (ex: `coverage_codes`)

### Exemplo Prático

```python
"DPS-01": {
    "text": "Selecione o seu vínculo profissional a seguir:",
    "internal_operation_type": "multiplication",
    "options": [],
    "dependencies": [],
    "configuration": {},
    "step": "step-1",
    "step_title": "Questionário de saúde",
    "category": "Questionário de saúde",
    "questionnaire_type": "dps",
    "type": "single_choice",
},
```

## 🎯 Como Adicionar Opções

### Estrutura Básica de uma Opção

```python
DPS_OPTIONS = {
    "DPS-XX": [
        {
            "identifier": "A",
            "text": "Texto da opção",
            "weight": {
                "value": 0,  # Valor do peso
                "operations": [  # Operações associadas
                    {
                        "type": "question",
                        "operation": "multiplication",
                        "question_id": "DPS-XX.1",
                    },
                    {
                        "type": "info",
                        "operation": "substitute",
                        "operation_value": 1,
                        "key": "coverage_codes",
                        "key_value": "1001",
                    }
                ]
            }
        }
    ]
}
```

### Tipos de Operação

#### 1. Operação de Pergunta (`type: "question"`)

Vincula a opção a outra pergunta:

```python
{
    "type": "question",
    "operation": "multiplication",
    "question_id": "DPS-02.1.1",
}
```

#### 2. Operação de Informação (`type: "info"`)

Define códigos de cobertura ou outras informações:

```python
{
    "type": "info",
    "operation": "substitute",
    "operation_value": 1,
    "key": "coverage_codes",
    "key_value": "1001",
}
```

### Exemplo Prático

```python
"DPS-02": [
    {
        "identifier": "A",
        "text": "HIV ou AIDS.",
        "weight": {
            "value": 4,
            "operations": [
                {
                    "type": "question",
                    "operation": "multiplication",
                    "question_id": "DPS-02.1.1",
                },
                {
                    "type": "info",
                    "operation": "substitute",
                    "operation_value": 1,
                    "key": "coverage_codes",
                    "key_value": "1001",
                }
            ]
        }
    }
]
```

## 🔗 Como Vincular Dependências

### Estrutura Básica de Dependência

```python
DPS_DEPENDENCIES = {
    "DPS-XX": [
        {
            "type": "question",
            "question_id": "DPS-YY",
            "question_options": ["A", "B"],
        },
        {
            "type": "info",
            "key": "profession",
            "key_value": ["Administrador(a)", "Comerciante"],
            "operation": "in",
        }
    ]
}
```

### Tipos de Dependência

#### 1. Dependência de Pergunta (`type: "question"`)

A pergunta só aparece se a pergunta referenciada tiver as opções especificadas:

```python
{
    "type": "question",
    "question_id": "DPS-01",
    "question_options": ["A", "B", "D"],
}
```

#### 2. Dependência de Informação (`type: "info"`)

A pergunta só aparece se a informação especificada estiver presente:

```python
{
    "type": "info",
    "key": "profession",
    "key_value": [
        "Administrador(a)",
        "Comerciante",
        "Lojista"
    ],
    "operation": "in",
}
```

#### 3. Dependência de Grupos (`question_groups`)

Para perguntas com grupos de opções:

```python
{
    "type": "question",
    "question_id": "DPS-02.3.1",
    "question_groups": ["a"],
    "strict": True,
}
```

### Campos Especiais

- `strict`: Define se a dependência é estrita (todas as condições devem ser atendidas)
- `question_groups`: Usado para perguntas com grupos de opções

### Exemplo Prático

```python
"DPS-01.1": [
    {
        "type": "question",
        "question_id": "DPS-01",
        "question_options": ["A", "B", "D"],
    },
],
"DPS-01.1.1": [
    {
        "type": "question",
        "question_id": "DPS-01.1",
        "question_options": ["A"],
    },
],
```

## 🚀 Execução de Migrações por Ambiente

Deve-se alterar a versão (linha 26 do arquivo migrate.py) e a data (método execute, linha 151, em self.clean_up)
para limpar perguntas antigas e definir perguntas novas na data informada.

### Configuração de Ambientes

O arquivo `migrate.py` contém configurações para diferentes ambientes:

```python
# DEV
mongo_db = "domain-dps-dev"
service_uri = "https://domain-dps-service-dev-913218268189.us-central1.run.app"

# STAGING
# mongo_db = "domain-dps-staging"
# service_uri = "https://domain-dps-service-staging-665135831263.us-central1.run.app"

# PROD
# mongo_db = "domain-dps"
# service_uri = "https://domain-dps-service-main-412214597190.us-east1.run.app"
```

### Como Executar a Migração

#### 1. Para Ambiente de Desenvolvimento (DEV)

```bash
cd /home/azos/Projects/scripts/migrations/dps/dps-4
python migrate.py
```

#### 2. Para Ambiente de Staging

1. Edite o arquivo `migrate.py`
2. Comente as linhas do DEV
3. Descomente as linhas do STAGING:

```python
# DEV
# mongo_db = "domain-dps-dev"
# service_uri = "https://domain-dps-service-dev-913218268189.us-central1.run.app"

# STAGING
mongo_db = "domain-dps-staging"
service_uri = "https://domain-dps-service-staging-665135831263.us-central1.run.app"
```

3. Execute:

```bash
python migrate.py
```

#### 3. Para Ambiente de Produção

1. Edite o arquivo `migrate.py`
2. Comente as linhas do DEV
3. Descomente as linhas do PROD:

```python
# DEV
# mongo_db = "domain-dps-dev"
# service_uri = "https://domain-dps-service-dev-913218268189.us-central1.run.app"

# PROD
mongo_db = "domain-dps"
service_uri = "https://domain-dps-service-main-412214597190.us-east1.run.app"
```

3. Execute:

```bash
python migrate.py
```

### Processo de Migração

A migração executa os seguintes passos:

1. **Limpeza** (`clean_up`): Remove questionários antigos
2. **Criação de Esqueletos** (`create_questions_skeletons`): Cria as perguntas básicas
3. **Criação do Questionário** (`create_questionnaire`): Cria o questionário principal
4. **Mapeamento** (`map_questions`): Mapeia IDs das perguntas
5. **Adição de Dependências** (`add_dependencies`): Vincula dependências
6. **Adição de Opções** (`add_options`): Adiciona opções às perguntas
7. **Validação** (`validate_questions`): Valida as perguntas criadas

### Logs e Monitoramento

```python
# Configurar nível de log
logging.basicConfig(level=os.environ.get("LOG_LEVEL") or logging.INFO)

# Para debug detalhado
export LOG_LEVEL=DEBUG
python migrate.py
```

## 📁 Estrutura de Arquivos

```
migrations/dps/dps-4/
├── migrate.py              # Script principal de migração
├── data/
│   ├── questions.py        # Perguntas principais
│   ├── questions_pt2.py     # Perguntas adicionais (parte 2)
│   ├── questions_pt3.py    # Perguntas adicionais (parte 3)
│   ├── options.py          # Opções principais
│   ├── options_pt2.py       # Opções adicionais (parte 2)
│   ├── options_pt3.py      # Opções adicionais (parte 3)
│   ├── dependencies.py    # Dependências principais
│   ├── dependencies_pt2.py # Dependências adicionais (parte 2)
│   └── dependencies_pt3.py# Dependências adicionais (parte 3)
```

### Organização Modular

O sistema utiliza arquivos separados (`_pt2`, `_pt3`) para organizar grandes quantidades de dados, facilitando a manutenção e evitando arquivos muito grandes.

## 💡 Exemplos Práticos

### Exemplo 1: Pergunta Simples com Opções

```python
# questions.py
"DPS-01": {
    "text": "Selecione o seu vínculo profissional a seguir:",
    "internal_operation_type": "multiplication",
    "options": [],
    "dependencies": [],
    "configuration": {},
    "step": "step-1",
    "step_title": "Questionário de saúde",
    "category": "Questionário de saúde",
    "questionnaire_type": "dps",
    "type": "single_choice",
},

# options.py
"DPS-01": [
    {"identifier": "A", "text": "Autônoma(o) informal.", "weight": {"value": 0}},
    {"identifier": "B", "text": "CNPJ (Cadastro Nacional da Pessoa Jurídica).", "weight": {"value": 0}},
    {"identifier": "C", "text": "Empregada(o) com carteira assinada.", "weight": {"value": 0}},
    {"identifier": "D", "text": "MEI (Microempreendedor individual).", "weight": {"value": 0}},
],
```

### Exemplo 2: Pergunta com Dependência

```python
# questions.py
"DPS-01.1": {
    "text": "Sua profissão envolve atividades manuais?",
    "internal_operation_type": "multiplication",
    "options": [],
    "dependencies": [],
    "configuration": {},
    "step": "step-1",
    "step_title": "Questionário de saúde",
    "category": "Questionário de saúde",
    "questionnaire_type": "dps",
    "type": "single_choice",
},

# dependencies.py
"DPS-01.1": [
    {
        "type": "question",
        "question_id": "DPS-01",
        "question_options": ["A", "B", "D"],
    },
],

# options.py
"DPS-01.1": [
    {"identifier": "A", "text": "Sim", "weight": {"value": 0}},
    {"identifier": "B", "text": "Não, somente atividades administrativas.", "weight": {"value": 0}},
],
```

### Exemplo 3: Pergunta com Operações Complexas

```python
# options.py
"DPS-02": [
    {
        "identifier": "A",
        "text": "HIV ou AIDS.",
        "weight": {
            "value": 4,
            "operations": [
                {
                    "type": "question",
                    "operation": "multiplication",
                    "question_id": "DPS-02.1.1",
                },
                {
                    "type": "info",
                    "operation": "substitute",
                    "operation_value": 1,
                    "key": "coverage_codes",
                    "key_value": "1001",
                },
                {
                    "type": "info",
                    "operation": "substitute",
                    "operation_value": 0,
                    "key": "coverage_codes",
                    "key_value": "1003",
                }
            ]
        }
    }
]
```

## ⚠️ Considerações Importantes

### 1. Identificadores Únicos

- Use identificadores únicos para perguntas (`DPS-XX`)
- Use identificadores únicos para opções (`A`, `B`, `C`, etc.)
- Mantenha consistência na nomenclatura

### 2. Dependências Circulares

- Evite dependências circulares entre perguntas
- Teste sempre o fluxo completo do questionário

### 3. Validação

- Execute sempre a validação após criar/modificar perguntas
- Verifique logs de erro durante a migração

### 4. Backup

- Sempre faça backup antes de executar migrações em produção
- Teste primeiro em ambiente de desenvolvimento

### 5. Versionamento

- Mantenha controle de versão das perguntas
- Documente mudanças significativas

## 🔧 Troubleshooting

### Problemas Comuns

1. **Erro de Conexão**: Verifique as URLs de serviço e banco de dados
2. **Dependências Não Funcionam**: Verifique se os IDs das perguntas estão corretos
3. **Opções Não Aparecem**: Verifique se as opções estão definidas no arquivo correto
4. **Validação Falha**: Verifique se todas as perguntas referenciadas existem

### Logs Úteis

```bash
# Para debug detalhado
export LOG_LEVEL=DEBUG
python migrate.py

# Para ver apenas erros
export LOG_LEVEL=ERROR
python migrate.py
```

---

**Última atualização**: Baseado nas modificações da branch `CENP-28-ajuste-subscricao-alteracao-na-escrita-de-perguntas`

**Arquivo de referência**: `migrations/dps/dps-4/migrate.py`
