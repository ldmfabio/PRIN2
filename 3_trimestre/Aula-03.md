# Aula 03 — Cadastrar, substituir, excluir e alterar produtos

**Disciplina:** Projeto Integrador II  
**Tecnologias:** FastAPI, MySQL e Pydantic 2  
**Sequência:** atualizar `database.py` → POST → PUT → DELETE → PATCH.

## Objetivos

- Executar alterações no MySQL a partir de requisições HTTP.
- Diferenciar criação, substituição e alteração parcial.
- Confirmar transações e interpretar os resultados do driver.
- Testar cada operação no Swagger, conferindo SQL, parâmetros e status.

O ponto de partida é a API com GET das [Aulas 01 e 02](Aula-01-02.md). Mantemos a tabela `produtos`, os campos `id`, `nome`, `categoria`, `preco` e a configuração `.env` já existente.

> **Organização:** POST, PUT e DELETE formam o percurso principal de 90 minutos. PATCH está incluído ao final como extensão: conclua os testes anteriores antes de iniciá-lo.

## 1. Conferir o projeto existente

### 1.1. Arquivos e importações

Abra a pasta do projeto no VSCode. Este material utiliza `main.py`, `database.py` e `schemas.py`.

No começo de `main.py`, confira a importação:

```python
from database import executar_sql
```

Não é necessário reinstalar bibliotecas nem recriar o banco. Usaremos:

| Biblioteca | Função nesta aula |
| --- | --- |
| FastAPI | Rotas, parâmetros e respostas HTTP |
| Uvicorn | Servidor executado com reload |
| MySQL Connector/Python | Conexão, cursor e SQL |
| python-dotenv | Configurações do `.env` |
| Pydantic | Validação dos corpos de entrada |

### 1.2. Executar e conferir os GET

No Terminal 1, se o servidor ainda não estiver em execução:

- Verifique se o ambiente virtual está ativado (venv ou .venv).
- Caso não estiver ativado, execute:
- `.\.venv\Scripts\Activate.ps1` (Windows)
- `source .venv/bin/activate` (Linux/macOS)

Só então depois execute:

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

Abra:

```text
http://127.0.0.1:8000/docs
```

Execute GET `/produtos`: espere 200. Confirme que GET por ID também funciona. Preserve os GET atuais, inclusive o filtro: ele pode estar em `/produtos?categoria=...` ou, no projeto local, em `/produtos_categoria?categoria=...`.

## 2. Atualizar `database.py`

### 2.1. Substituir o arquivo

A versão inicial apenas retornava registros de SELECT. Agora a função precisa distinguir leitura de escrita.

**Substitua o conteúdo de `database.py` por:**

```python
import os
from pathlib import Path

import mysql.connector
from dotenv import load_dotenv

load_dotenv(Path(__file__).with_name(".env"))


def executar_sql(sql, parametros=(), escrita=False):
    conexao = mysql.connector.connect(
        host=os.environ["DB_HOST"],
        port=int(os.environ["DB_PORT"]),
        database=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
    )

    cursor = None

    try:
        cursor = conexao.cursor(dictionary=True)
        cursor.execute(sql, parametros)

        if escrita:
            resultado = {
                "id_gerado": cursor.lastrowid,
                "linhas_afetadas": cursor.rowcount,
            }
            conexao.commit()
            return resultado

        else:
            return cursor.fetchall()

    except Exception:
        conexao.rollback()
        raise

    finally:
        if cursor is not None:
            cursor.close()
        conexao.close()
```

### 2.2. Entender os argumentos e os retornos

| Argumento | Significado |
| --- | --- |
| `sql` | Texto com a estrutura do comando |
| `parametros` | Tupla com os valores correspondentes aos marcadores `%s` |
| `escrita` | `False` para consulta; `True` para INSERT, UPDATE e DELETE |

`connect` abre a conexão; `cursor` é o objeto que envia comandos e recupera resultados. `dictionary=True` organiza cada registro como um dicionário com os nomes das colunas.

```python
cursor.execute(sql, parametros)
```

Essa linha executa o comando com os valores separados da estrutura. `%s` é usado também para números; não coloque aspas ao redor do marcador.

| Caminho | Retorno |
| --- | --- |
| Leitura | Lista de registros, obtida com `fetchall()` |
| Escrita | Dicionário com `id_gerado` e `linhas_afetadas` |

`id_gerado`, obtido por `lastrowid`, é utilizado no INSERT. Para exclusão, utilizaremos `linhas_afetadas`, obtido por `rowcount`. Não interprete `lastrowid` como identificador útil de um UPDATE ou DELETE.

> **Atenção:** não deixe `return cursor.fetchall()` imediatamente após `cursor.execute`. Isso encerraria a função antes do `if escrita`, impedindo que a escrita chegasse ao commit e ao retorno do dicionário.

### 2.3. Transação e tratamento de falhas

Uma transação reúne operações que podem ser confirmadas ou desfeitas em conjunto. No Connector/Python, o autocommit é desativado por padrão.

- `commit()`: confirma as alterações da transação.
- `rollback()`: desfaz alterações ainda não confirmadas.
- `try`: tenta executar o trabalho.
- `except`: solicita rollback se houver falha; `raise` repassa o erro.
- `finally`: fecha cursor e conexão, inclusive quando há return ou erro.

O `else` deixa o caminho de leitura explícito; ele seria dispensável depois de um `return` no `if`.

Cada chamada desta função abre uma conexão e confirma uma escrita individualmente. Várias chamadas separadas não constituem uma única transação. Nesta aula, as verificações e releituras de PUT/PATCH são simplificadas para uso individual no laboratório; alterações simultâneas exigiriam outro tratamento transacional.

**Conferência:** salve e repita GET `/produtos`. A listagem deve continuar funcionando.

## 3. Criar o POST

### 3.1. Criar ou atualizar `schemas.py`

O cliente enviará os dados no corpo JSON. Antes do INSERT, validaremos esses dados com Pydantic.

Crie `schemas.py` com o código abaixo. Se `ProdutoEntrada` já existir, confira a definição; não crie outra classe com o mesmo nome.

```python
from decimal import Decimal

from pydantic import BaseModel, ConfigDict, Field


class ProdutoEntrada(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    nome: str = Field(min_length=1, max_length=100)
    categoria: str = Field(min_length=1, max_length=50)
    preco: Decimal = Field(ge=0, max_digits=10, decimal_places=2)
```

| Recurso | Efeito |
| --- | --- |
| `BaseModel` | Base para o modelo de entrada |
| `Field` | Define limites de tamanho e valor |
| `Decimal` | Representa valores decimais; é da biblioteca padrão |
| `str_strip_whitespace=True` | Remove espaços nas extremidades antes da validação |
| `extra="forbid"` | Rejeita propriedades não previstas |
| `ge=0` | Exige preço não negativo |

Os três campos são obrigatórios. O modelo não cria tabelas nem executa SQL. Pydantic pode converter entradas compatíveis, como preço em texto, para `Decimal`.

### 3.2. Conferir as importações de `main.py`

No começo de `main.py`, mantenha os recursos já utilizados pelos GET e confira estas importações:

```python
from fastapi import FastAPI, HTTPException, Path, Query, Request, Response
from database import executar_sql
from schemas import ProdutoEntrada
```

### 3.3. Acrescentar a rota POST

**Ao final de `main.py`, acrescente:**

```python
@app.post("/produtos", status_code=201)
def criar_produto(produto: ProdutoEntrada, response: Response):
    sql = """
        INSERT INTO produtos (nome, categoria, preco)
        VALUES (%s, %s, %s)
    """.strip()

    parametros = (produto.nome, produto.categoria, produto.preco)
    resultado = executar_sql(sql, parametros, escrita=True)
    produto_id = resultado["id_gerado"]

    response.headers["Location"] = f"/produtos/{produto_id}"

    return {
        "dados": {
            "id": produto_id,
            "nome": produto.nome,
            "categoria": produto.categoria,
            "preco": format(produto.preco, ".2f"),
        },
        "didatica": {
            "sql": sql,
            "parametros": [
                produto.nome,
                produto.categoria,
                format(produto.preco, ".2f"),
            ],
        },
    }
```

`status_code=201` informa que um recurso foi criado. `produto: ProdutoEntrada` faz o FastAPI validar o corpo antes de chamar a função.

A tupla acompanha a ordem do INSERT: nome, categoria e preço. `escrita=True` solicita commit. O identificador vem de `AUTO_INCREMENT`, por meio de `lastrowid`.

`Response` permite acrescentar o cabeçalho `Location`, com o caminho do novo recurso. O retorno usa o ID gerado e os dados validados; esta rota executa somente um INSERT, sem SELECT adicional.

Mantemos a propriedade `didatica` nos retornos para apresentar o SQL e seus parâmetros. Se seu projeto local usa `sintaxesql`, substitua essa chave por `didatica` também nos GET, para padronizar o contrato. A mudança do nome não modifica a execução no banco.

### 3.4. Testar um cadastro válido

Salve e atualize `/docs`. Abra **POST /produtos → Try it out** e envie:

```json
{
  "nome": "Teclado",
  "categoria": "Informática",
  "preco": "89.90"
}
```

Clique em Execute uma vez e confira:

1. Código 201.
2. ID em `dados.id` — anote esse número como **ID_A**.
3. Cabeçalho `location` apontando para `/produtos/ID_A`.
4. INSERT e três parâmetros no bloco `didatica`.
5. GET `/produtos/ID_A` retornando o produto.

`ID_A` é apenas uma indicação neste texto: no formulário, digite o número real.

Confira também no Workbench:

```sql
SELECT id, nome, categoria, preco
FROM aula_rest.produtos
ORDER BY id;
```

### 3.5. Testar a validação

Envie preço negativo:

```json
{
  "nome": "Teclado",
  "categoria": "Informática",
  "preco": "-1.00"
}
```

Espere 422. Repita omitindo `nome`: também deve retornar 422. Nenhum INSERT é executado nessas falhas de validação.

> **JSON:** use aspas duplas; não use comentários nem vírgula após o último elemento. Preços nos exemplos usam texto com ponto decimal. Na resposta, o preço é texto com duas casas por escolha do contrato.

Repetir um POST válido pode gerar outro produto. Ainda não há regra de unicidade do nome nem higienização das categorias.

**Ponto de chegada:** cadastrar e consultar um produto pelo ID gerado.

## 4. Criar o PUT

### 4.1. Definir a substituição

PUT `/produtos/{produto_id}` substitui todos os campos editáveis do produto nesta API: nome, categoria e preço. O ID permanece o mesmo. Reutilizaremos `ProdutoEntrada`, portanto todos os campos continuam obrigatórios.

Nesta implementação, ID inexistente retorna 404; o PUT não cria um novo produto.

### 4.2. Acrescentar a rota

**Ao final de `main.py`, depois do POST, acrescente:**

```python
@app.put("/produtos/{produto_id}")
def substituir_produto(
    produto: ProdutoEntrada,
    produto_id: int = Path(gt=0),
):
    sql_select = "SELECT id, nome, categoria, preco FROM produtos WHERE id = %s"
    parametros_select = (produto_id,)
    existentes = executar_sql(sql_select, parametros_select)

    if not existentes:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    sql_update = """
        UPDATE produtos
        SET nome = %s, categoria = %s, preco = %s
        WHERE id = %s
    """.strip()

    parametros_update = (
        produto.nome,
        produto.categoria,
        produto.preco,
        produto_id,
    )

    executar_sql(sql_update, parametros_update, escrita=True)
    atualizados = executar_sql(sql_select, parametros_select)

    if not atualizados:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    return {
        "dados": representar_produto(atualizados[0]),
        "didatica": {
            "operacoes": [
                {"sql": sql_select, "parametros": [produto_id]},
                {
                    "sql": sql_update,
                    "parametros": [
                        produto.nome,
                        produto.categoria,
                        format(produto.preco, ".2f"),
                        produto_id,
                    ],
                },
                {"sql": sql_select, "parametros": [produto_id]},
            ]
        },
    }
```

### 4.3. Entender as operações

O percurso é SELECT → UPDATE → SELECT:

1. A consulta inicial verifica a existência do produto.
2. O UPDATE substitui os campos e recebe commit na função do banco.
3. A consulta final recupera a representação armazenada.

Por isso, `didatica.operacoes` é uma lista com os três comandos, na ordem da execução. Não há uma única instrução SQL escondendo as demais.

A ordem dos parâmetros é nome, categoria, preço e ID. **O WHERE limita a alteração ao produto solicitado.** Não remova essa condição.

Não usamos `linhas_afetadas == 0` para decidir que o produto não existe: quando os novos valores são iguais aos antigos, o MySQL pode informar zero linhas modificadas. A consulta inicial permite distinguir essa situação.

### 4.4. Testar o PUT

Salve, atualize `/docs` e abra **PUT /produtos/{produto_id} → Try it out**.

Informe ID_A e envie:

```json
{
  "nome": "Teclado USB",
  "categoria": "Informática",
  "preco": "79.90"
}
```

Espere 200. Confira o mesmo ID, os novos valores e os três comandos. Consulte o produto pelo GET e no Workbench.

Agora execute novamente o mesmo PUT, com os mesmos valores. Deve continuar retornando 200. Esse teste ilustra a idempotência do PUT: repetir a mesma substituição mantém o mesmo estado pretendido do recurso.

### 4.5. Testar entradas incompletas e IDs

Envie somente:

```json
{
  "preco": "74.90"
}
```

Espere 422, pois nome e categoria continuam obrigatórios. Esse corpo será permitido no PATCH, não no nosso PUT.

Com um corpo completo válido, teste um ID inexistente: espere 404. Para ID zero ou negativo, espere 422.

**Ponto de chegada:** substituir um produto e compreender por que os três campos são enviados.

## 5. Criar o DELETE

### 5.1. Acrescentar a rota

**Ao final de `main.py`, depois do PUT, acrescente:**

```python
@app.delete("/produtos/{produto_id}")
def excluir_produto(produto_id: int = Path(gt=0)):
    sql = "DELETE FROM produtos WHERE id = %s"
    parametros = (produto_id,)
    resultado = executar_sql(sql, parametros, escrita=True)

    if resultado["linhas_afetadas"] == 0:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    return {
        "dados": {
            "id": produto_id,
            "mensagem": "Produto excluído",
        },
        "didatica": {
            "sql": sql,
            "parametros": [produto_id],
        },
    }
```

DELETE não recebe corpo nesta API: o ID do caminho identifica o produto a excluir.

O SQL contém WHERE. Se nenhuma linha foi excluída, retornamos 404. Caso contrário, retornamos 200 com confirmação e o SQL executado.

Escolhemos 200 para mostrar o corpo didático. Seria possível projetar uma exclusão bem-sucedida com 204; nesse caso, não se deve enviar corpo JSON.

### 5.2. Testar a exclusão

Salve, atualize `/docs` e abra **DELETE /produtos/{produto_id} → Try it out**.

1. Informe ID_A e execute: espere 200, com a mensagem de exclusão.
2. Execute GET do mesmo ID: espere 404.
3. Repita DELETE do mesmo ID: espere 404.
4. Confira no Workbench que o registro não aparece mais.

Repetir a exclusão mantém o mesmo efeito pretendido — produto ausente — embora as respostas possam ter códigos diferentes. Isso é compatível com a idempotência do DELETE.

**Ponto de chegada:** POST, PUT e DELETE funcionando, com comprovação pelo GET.

## 6. Criar o PATCH

### 6.1. Diferenciar PUT e PATCH

| Operação | O que enviar |
| --- | --- |
| PUT | Nome, categoria e preço |
| PATCH | Apenas os campos que deseja alterar |

PATCH também utiliza UPDATE no banco. A diferença está no contrato HTTP e no modo como o backend interpreta os campos omitidos.

Como o produto usado anteriormente foi excluído, crie outro pelo POST válido e anote o novo identificador como **ID_B**. Não tente reutilizar ID_A.

### 6.2. Acrescentar o modelo parcial em `schemas.py`

Altere a importação do Pydantic para incluir `field_validator`:

```python
from pydantic import BaseModel, ConfigDict, Field, field_validator
```

Mantenha `ProdutoEntrada` e **acrescente abaixo dela**:

```python
class ProdutoAtualizacaoParcial(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    nome: str | None = Field(default=None, min_length=1, max_length=100)
    categoria: str | None = Field(default=None, min_length=1, max_length=50)
    preco: Decimal | None = Field(
        default=None, ge=0, max_digits=10, decimal_places=2
    )

    @field_validator("nome", "categoria", "preco")
    @classmethod
    def rejeitar_nulo(cls, valor):
        if valor is None:
            raise ValueError("O campo pode ser omitido, mas não pode ser null")
        return valor
```

Os valores padrão permitem omitir campos. O validador rejeita `null` explicitamente enviado: as colunas do banco são NOT NULL.

| Corpo | Interpretação |
| --- | --- |
| `{"preco": "74.90"}` | Alterar preço; preservar nome e categoria |
| `{"preco": null}` | Inválido: não aceitamos apagar o preço |
| `{}` | Nenhuma alteração solicitada; a rota responderá 400 |

O validador é executado para campos fornecidos. Campos omitidos usam o padrão e serão excluídos do dicionário de alterações. Nome e categoria vazios, preços negativos e campos extras continuam inválidos.

### 6.3. Atualizar importações de `main.py`

Acrescente, junto das importações iniciais:

```python
from decimal import Decimal
```

Substitua a importação dos schemas por:

```python
from schemas import ProdutoEntrada, ProdutoAtualizacaoParcial
```

Salve `schemas.py` antes de importar a nova classe.

### 6.4. Acrescentar a rota PATCH

**Ao final de `main.py`, depois do DELETE, acrescente:**

```python
@app.patch("/produtos/{produto_id}")
def alterar_produto_parcialmente(
    produto: ProdutoAtualizacaoParcial,
    produto_id: int = Path(gt=0),
):
    alteracoes = produto.model_dump(exclude_unset=True)

    if not alteracoes:
        raise HTTPException(status_code=400, detail="Envie ao menos um campo")

    sql_select = "SELECT id, nome, categoria, preco FROM produtos WHERE id = %s"
    existentes = executar_sql(sql_select, (produto_id,))

    if not existentes:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    campos = []
    valores = []

    for campo in ("nome", "categoria", "preco"):
        if campo in alteracoes:
            campos.append(f"{campo} = %s")
            valores.append(alteracoes[campo])

    sql_update = "UPDATE produtos SET " + ", ".join(campos) + " WHERE id = %s"
    parametros_update = tuple(valores) + (produto_id,)

    executar_sql(sql_update, parametros_update, escrita=True)
    atualizados = executar_sql(sql_select, (produto_id,))

    if not atualizados:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    parametros_exibicao = [
        str(valor) if isinstance(valor, Decimal) else valor
        for valor in parametros_update
    ]

    return {
        "dados": representar_produto(atualizados[0]),
        "didatica": {
            "operacoes": [
                {"sql": sql_select, "parametros": [produto_id]},
                {"sql": sql_update, "parametros": parametros_exibicao},
                {"sql": sql_select, "parametros": [produto_id]},
            ]
        },
    }
```

### 6.5. Entender o código novo

```python
alteracoes = produto.model_dump(exclude_unset=True)
```

Gera um dicionário apenas com campos enviados. Se o cliente enviou somente preço, nome e categoria não entram nesse dicionário. Não usamos apenas `model_dump()`, pois os valores padrão dos campos omitidos poderiam aparecer como None.

O laço percorre uma lista fixa de nomes permitidos:

```python
for campo in ("nome", "categoria", "preco"):
```

Os nomes inseridos na estrutura SQL vêm dessa lista definida pelo programador, não de texto livre enviado pelo cliente. Os valores permanecem em parâmetros `%s`.

Para o corpo `{"preco": "74.90"}`, teremos:

```sql
UPDATE produtos SET preco = %s WHERE id = %s
```

`campos` reúne as atribuições; `join` as separa com vírgulas. `tuple(valores) + (produto_id,)` acrescenta o ID como último parâmetro. A ordem dos marcadores acompanha a ordem dos valores.

A compreensão de lista em `parametros_exibicao` transforma decimais em texto somente para o retorno didático. A execução recebe os valores Decimal originais.

Assim como no PUT, as três operações executadas aparecem na resposta. Repetir uma atribuição absoluta como esta mantém o mesmo valor, mas PATCH, em geral, não garante idempotência para qualquer formato de operação.

### 6.6. Testar a alteração parcial

Salve, atualize `/docs`, abra PATCH e informe ID_B. **Substitua todo o corpo de exemplo do Swagger**, deixando apenas:

```json
{
  "preco": "74.90"
}
```

Espere 200. Confirme pelo GET que nome e categoria foram preservados e que somente o preço mudou. O UPDATE deve conter somente `preco` no SET.

Depois envie:

```json
{
  "nome": "Teclado compacto",
  "preco": "69.90"
}
```

Nome e preço devem mudar, preservando categoria. Confira as duas atribuições no SQL.

### 6.7. Testar os erros do PATCH

| Teste | Esperado |
| --- | --- |
| Corpo `{}` | 400: envie ao menos um campo |
| `{"preco": null}` | 422 |
| `{"preco": "-1.00"}` | 422 |
| `{"nome": "   "}` | 422 |
| `{"estoque": 10}` | 422 |
| Corpo válido com ID inexistente | 404 |
| ID zero ou negativo | 422 |

Para observar o 404, use um corpo válido e não vazio. Uma requisição com vários problemas pode ser rejeitada antes por outra regra.

**Ponto de chegada:** atualizar apenas os campos enviados sem sobrescrever os demais.

## 7. Teste integrado e códigos de retorno

Faça um ciclo com um produto criado para o teste:

| Ordem | Requisição | Esperado |
| --- | --- | --- |
| 1 | POST válido | 201 e ID gerado |
| 2 | GET do ID | 200 e dados cadastrados |
| 3 | PUT completo | 200 e campos substituídos |
| 4 | Repetir PUT idêntico | 200 |
| 5 | PUT incompleto | 422 |
| 6 | DELETE | 200 |
| 7 | GET do excluído | 404 |
| 8 | Repetir DELETE | 404 |
| 9 | Novo POST para testar PATCH | 201 e outro ID |
| 10 | PATCH somente com preço | 200; outros campos preservados |
| 11 | PATCH vazio | 400 |
| 12 | PATCH com null | 422 |

O status é parte da resposta HTTP, não apenas uma propriedade do JSON. Uma falha de conexão com a API pode não produzir resposta HTTP; já nosso handler de falha do driver retorna 500.

> **Se uma escrita retornar 500:** consulte os dados antes de repetir. Pode ter ocorrido commit seguido de erro na montagem da resposta; um novo POST pode duplicar o cadastro.

## 8. Códigos HTTP para consulta


| Família | Significado geral                            |
| ------- | -------------------------------------------- |
| 1xx     | Informação provisória                        |
| 2xx     | Sucesso                                      |
| 3xx     | Redirecionamento                             |
| 4xx     | Problema relacionado à requisição do cliente |
| 5xx     | Falha do servidor                            |

| Código                        | Significado                      | Exemplo                                           |
| ----------------------------- | -------------------------------- | ------------------------------------------------- |
| **200 OK**                    | Operação bem-sucedida            | GET com produtos ou lista vazia                   |
| **201 Created**               | Recurso criado                   | POST válido                                       |
| **204 No Content**            | Sucesso sem corpo                | Uma possível resposta de exclusão em outra aula   |
| **400 Bad Request**           | Requisição inválida              | Erro de entrada tratado pela aplicação            |
| **401 Unauthorized**          | Autenticação ausente ou inválida | Credenciais necessárias                           |
| **403 Forbidden**             | Operação não autorizada          | Usuário sem permissão                             |
| **404 Not Found**             | Recurso não encontrado           | ID de produto inexistente                         |
| **405 Method Not Allowed**    | Método não aceito no caminho     | DELETE em `/produtos`, que ainda não o implementa |
| **409 Conflict**              | Conflito com o estado atual      | Violação de unicidade tratada pela API            |
| **422 Unprocessable Content** | Entrada não atende à validação   | Preço negativo ou ID não inteiro                  |
| **500 Internal Server Error** | Falha interna                    | Erro de banco tratado pelo nosso handler          |

A API desta aula produz os códigos conforme as operações implementadas; não implementa autenticação nem tratamento de duplicidade por nome. Não retornará automaticamente todos os códigos da tabela.

**O status faz parte do protocolo HTTP.** Retornar um corpo `{"codigo": 404}` com status HTTP 200 não equivale a responder 404.

Não confunda status HTTP com mensagens locais: “conexão recusada” antes de alcançar a API não é uma resposta HTTP 500. O cliente pode nem ter conseguido conversar com o servidor.


## 9. Alternativas ao Swagger no VSCode


O foco da aula é `/docs`. Depois de compreender as operações, você pode testar o mesmo contrato por outro cliente. Nenhuma mudança no backend é necessária.

### 9.1. RapidAPI Client

Se a extensão RapidAPI Client estiver disponível no ambiente do laboratório:

1. Abra a extensão no VSCode e crie uma requisição HTTP.
2. Selecione GET.
3. Informe `http://127.0.0.1:8000/produtos`.
4. Envie e observe status, cabeçalhos e corpo.
5. Teste o filtro na URL: `http://127.0.0.1:8000/produtos?categoria=Papelaria`.
6. Para cadastro, selecione POST e use a URL sem o filtro.
7. Na área de corpo, escolha JSON e cole o exemplo de cadastro.
8. Confira o cabeçalho `Content-Type: application/json` e envie.

Os nomes dos controles podem variar com a versão da extensão.

### 9.2. Postman

Se utilizar a extensão Postman no VSCode ou o aplicativo desktop:

1. Crie uma requisição GET para `http://127.0.0.1:8000/produtos` e clique em **Send**.
2. Para filtros, utilize **Params** com chave `categoria` e valor `Papelaria`.
3. Para cadastrar, escolha POST para `/produtos`.
4. Em **Body**, utilize **raw → JSON** e insira o exemplo de cadastro.
5. Confira `Content-Type: application/json`, envie e observe o `201`.

Uma interface web pode exigir um agente local para alcançar `127.0.0.1`. Para esta aula, prefira Swagger no navegador local ou um cliente executado no computador do projeto.


Para PUT, use `/produtos/ID_EXISTENTE`, escolha o método PUT e envie nome, categoria e preço em JSON. Para DELETE, escolha DELETE no mesmo endereço e não envie corpo. Para PATCH, escolha PATCH e envie apenas o campo desejado. Substitua `ID_EXISTENTE` pelo identificador real. Os códigos e efeitos são os mesmos dos testes no Swagger.

## 10. Problemas que vale conferir

| Sintoma | Causa possível / conferência |
| --- | --- |
| `unexpected keyword argument 'escrita'` | A função importada não é a versão atualizada; confira arquivo e assinatura |
| `list indices must be integers or slices, not str` ao ler `id_gerado` | O caminho de escrita devolveu lista; confira return antecipado e arquivo importado |
| Alteração não aparece no banco | Confira `escrita=True`, commit e conexão correta |
| 422 no PUT | Todos os campos do modelo são obrigatórios |
| 422 no PATCH com campos extras | O modelo permite somente nome, categoria e preço |
| Operação nova não aparece no Swagger | Salve, confira reload sem erros e atualize `/docs` |
| Banco retorna erro | Confira mensagem no terminal do servidor |

Se precisar identificar a função utilizada, coloque temporariamente antes de uma chamada:

```python
import inspect

print(inspect.getfile(executar_sql))
print(inspect.signature(executar_sql))
```

O arquivo e a assinatura aparecerão no terminal. Remova o diagnóstico após conferir.

## 11. Conferência final

- [ ] GET continua funcionando após alterar o acesso ao banco.
- [ ] POST válido retorna 201, ID e Location; entrada inválida retorna 422.
- [ ] PUT completo retorna 200, inclusive ao repetir valores iguais.
- [ ] DELETE remove o produto; GET posterior retorna 404.
- [ ] PATCH altera somente os campos enviados.
- [ ] PATCH vazio retorna 400; null explícito retorna 422.
- [ ] Todas as operações usam `didatica` para apresentar os comandos.

## 12. Arquivos consolidados para conferência

Compare com a implementação construída nas etapas. Não acrescente outra cópia das mesmas rotas ao final do arquivo: substitua o conteúdo correspondente se precisar corrigir diferenças.

Esta versão consolidada mantém os GET do projeto local: `/produtos`, `/produtos/{produto_id}` e `/produtos_categoria`. Se você usa o filtro dentro de GET `/produtos`, pode preservar sua organização: as operações de escrita são as mesmas.

### 12.1. `database.py`

```python
import os
from pathlib import Path

import mysql.connector
from dotenv import load_dotenv

load_dotenv(Path(__file__).with_name(".env"))


def executar_sql(sql, parametros=(), escrita=False):
    conexao = mysql.connector.connect(
        host=os.environ["DB_HOST"],
        port=int(os.environ["DB_PORT"]),
        database=os.environ["DB_NAME"],
        user=os.environ["DB_USER"],
        password=os.environ["DB_PASSWORD"],
    )

    cursor = None

    try:
        cursor = conexao.cursor(dictionary=True)
        cursor.execute(sql, parametros)

        if escrita:
            resultado = {
                "id_gerado": cursor.lastrowid,
                "linhas_afetadas": cursor.rowcount,
            }
            conexao.commit()
            return resultado

        else:
            return cursor.fetchall()

    except Exception:
        conexao.rollback()
        raise

    finally:
        if cursor is not None:
            cursor.close()
        conexao.close()
```

### 12.2. `schemas.py`

```python
from decimal import Decimal

from pydantic import BaseModel, ConfigDict, Field, field_validator


class ProdutoEntrada(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    nome: str = Field(min_length=1, max_length=100)
    categoria: str = Field(min_length=1, max_length=50)
    preco: Decimal = Field(ge=0, max_digits=10, decimal_places=2)


class ProdutoAtualizacaoParcial(BaseModel):
    model_config = ConfigDict(str_strip_whitespace=True, extra="forbid")

    nome: str | None = Field(default=None, min_length=1, max_length=100)
    categoria: str | None = Field(default=None, min_length=1, max_length=50)
    preco: Decimal | None = Field(
        default=None, ge=0, max_digits=10, decimal_places=2
    )

    @field_validator("nome", "categoria", "preco")
    @classmethod
    def rejeitar_nulo(cls, valor):
        if valor is None:
            raise ValueError("O campo pode ser omitido, mas não pode ser null")
        return valor
```

### 12.3. `main.py`

A importação abaixo utiliza `database.py`. Se manteve `database_01.py`, adapte-a. Se o arquivo principal se chama `main_01.py`, use `main_01:app` ao iniciar o servidor.

```python
import logging
from decimal import Decimal

from fastapi import FastAPI, HTTPException, Path, Query, Request, Response
from fastapi.responses import JSONResponse
from mysql.connector import Error as MySQLError

from database import executar_sql
from schemas import ProdutoEntrada, ProdutoAtualizacaoParcial

app = FastAPI(title="API de produtos — Projeto Integrador II")


@app.exception_handler(MySQLError)
def erro_de_banco(request: Request, exc: MySQLError):
    logging.getLogger("uvicorn.error").error("Erro no MySQL: %s", exc)
    return JSONResponse(
        status_code=500,
        content={"detail": "Não foi possível acessar o banco de dados."},
    )


def representar_produto(produto):
    return {
        "id": produto["id"],
        "nome": produto["nome"],
        "categoria": produto["categoria"],
        "preco": format(produto["preco"], ".2f"),
    }


@app.get("/produtos")
def listar_produtos():
    sql = "SELECT id, nome, categoria, preco FROM produtos ORDER BY id"
    produtos = executar_sql(sql)
    return {
        "dados": [representar_produto(produto) for produto in produtos],
        "didatica": {"sql": sql, "parametros": []},
    }


@app.get("/produtos/{produto_id}")
def consultar_produto(produto_id: int = Path(gt=0)):
    sql = "SELECT id, nome, categoria, preco FROM produtos WHERE id = %s"
    parametros = (produto_id,)
    produtos = executar_sql(sql, parametros)
    if not produtos:
        raise HTTPException(status_code=404, detail="Produto não encontrado")
    return {
        "dados": representar_produto(produtos[0]),
        "didatica": {"sql": sql, "parametros": list(parametros)},
    }


@app.get("/produtos_categoria")
def listar_produtos_por_categoria(
    categoria: str | None = Query(default=None, min_length=1, max_length=50),
):
    sql = "SELECT id, nome, categoria, preco FROM produtos"
    parametros = ()
    if categoria is not None:
        sql += " WHERE categoria = %s"
        parametros = (categoria,)
    sql += " ORDER BY id"
    produtos = executar_sql(sql, parametros)
    return {
        "dados": [representar_produto(produto) for produto in produtos],
        "didatica": {"sql": sql, "parametros": list(parametros)},
    }


@app.post("/produtos", status_code=201)
def criar_produto(produto: ProdutoEntrada, response: Response):
    sql = """
        INSERT INTO produtos (nome, categoria, preco)
        VALUES (%s, %s, %s)
    """.strip()

    parametros = (produto.nome, produto.categoria, produto.preco)
    resultado = executar_sql(sql, parametros, escrita=True)
    produto_id = resultado["id_gerado"]

    response.headers["Location"] = f"/produtos/{produto_id}"

    return {
        "dados": {
            "id": produto_id,
            "nome": produto.nome,
            "categoria": produto.categoria,
            "preco": format(produto.preco, ".2f"),
        },
        "didatica": {
            "sql": sql,
            "parametros": [
                produto.nome,
                produto.categoria,
                format(produto.preco, ".2f"),
            ],
        },
    }


@app.put("/produtos/{produto_id}")
def substituir_produto(
    produto: ProdutoEntrada,
    produto_id: int = Path(gt=0),
):
    sql_select = "SELECT id, nome, categoria, preco FROM produtos WHERE id = %s"
    parametros_select = (produto_id,)
    existentes = executar_sql(sql_select, parametros_select)

    if not existentes:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    sql_update = """
        UPDATE produtos
        SET nome = %s, categoria = %s, preco = %s
        WHERE id = %s
    """.strip()

    parametros_update = (
        produto.nome,
        produto.categoria,
        produto.preco,
        produto_id,
    )

    executar_sql(sql_update, parametros_update, escrita=True)
    atualizados = executar_sql(sql_select, parametros_select)

    if not atualizados:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    return {
        "dados": representar_produto(atualizados[0]),
        "didatica": {
            "operacoes": [
                {"sql": sql_select, "parametros": [produto_id]},
                {
                    "sql": sql_update,
                    "parametros": [
                        produto.nome,
                        produto.categoria,
                        format(produto.preco, ".2f"),
                        produto_id,
                    ],
                },
                {"sql": sql_select, "parametros": [produto_id]},
            ]
        },
    }


@app.delete("/produtos/{produto_id}")
def excluir_produto(produto_id: int = Path(gt=0)):
    sql = "DELETE FROM produtos WHERE id = %s"
    parametros = (produto_id,)
    resultado = executar_sql(sql, parametros, escrita=True)

    if resultado["linhas_afetadas"] == 0:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    return {
        "dados": {
            "id": produto_id,
            "mensagem": "Produto excluído",
        },
        "didatica": {
            "sql": sql,
            "parametros": [produto_id],
        },
    }


@app.patch("/produtos/{produto_id}")
def alterar_produto_parcialmente(
    produto: ProdutoAtualizacaoParcial,
    produto_id: int = Path(gt=0),
):
    alteracoes = produto.model_dump(exclude_unset=True)

    if not alteracoes:
        raise HTTPException(status_code=400, detail="Envie ao menos um campo")

    sql_select = "SELECT id, nome, categoria, preco FROM produtos WHERE id = %s"
    existentes = executar_sql(sql_select, (produto_id,))

    if not existentes:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    campos = []
    valores = []

    for campo in ("nome", "categoria", "preco"):
        if campo in alteracoes:
            campos.append(f"{campo} = %s")
            valores.append(alteracoes[campo])

    sql_update = "UPDATE produtos SET " + ", ".join(campos) + " WHERE id = %s"
    parametros_update = tuple(valores) + (produto_id,)

    executar_sql(sql_update, parametros_update, escrita=True)
    atualizados = executar_sql(sql_select, (produto_id,))

    if not atualizados:
        raise HTTPException(status_code=404, detail="Produto não encontrado")

    parametros_exibicao = [
        str(valor) if isinstance(valor, Decimal) else valor
        for valor in parametros_update
    ]

    return {
        "dados": representar_produto(atualizados[0]),
        "didatica": {
            "operacoes": [
                {"sql": sql_select, "parametros": [produto_id]},
                {"sql": sql_update, "parametros": parametros_exibicao},
                {"sql": sql_select, "parametros": [produto_id]},
            ]
        },
    }
```

### 12.4. Configuração e dependências

Preserve o `.env` que já funciona no seu computador. Não substitua suas credenciais por valores de exemplo. O `.env` continua fora do Git:

```gitignore
.venv/
.env
__pycache__/
```

Não há novos pacotes obrigatórios nesta aula. Se precisar registrar novamente as dependências no Terminal 2:

```powershell
.\.venv\Scripts\python.exe -m pip freeze > requirements.txt
```

## 13. Referências

- [FastAPI — corpo da requisição](https://fastapi.tiangolo.com/tutorial/body/)
- [FastAPI — PUT, PATCH e exclude_unset](https://fastapi.tiangolo.com/tutorial/body-updates/)
- [Pydantic — validadores](https://docs.pydantic.dev/latest/concepts/validators/)
- [MySQL Connector/Python — execute](https://dev.mysql.com/doc/connector-python/en/connector-python-api-mysqlcursor-execute.html)
- [MySQL Connector/Python — commit](https://dev.mysql.com/doc/connector-python/en/connector-python-api-mysqlconnection-commit.html)
