# Ficha de RPG D&D 5ed. em Banco de Dados SQL
 
Modelo físico de banco de dados relacional para armazenar **fichas de personagem de Dungeons & Dragons 5ª Edição**, escrito em SQL compatível com **Oracle Database 23ai / 26ai** (incluindo o [Oracle FreeSQL](https://freesql.com)).
 
O projeto parte de um modelo lógico (feito no [brModelo Web](https://app.brmodeloweb.com)) e o traduz para um script DDL completo, com chaves, restrições de integridade e índices.
 
> ⚠️ **Projeto não oficial.** Dungeons & Dragons é marca registrada da Wizards of the Coast LLC. Este repositório contém apenas uma estrutura de dados e não inclui texto, regras ou conteúdo protegido dos livros oficiais.
 
---
 
## 📑 Sumário
 
- [O que o banco armazena](#-o-que-o-banco-armazena)
- [Estrutura do repositório](#-estrutura-do-repositório)
- [Como executar](#-como-executar)
- [Visão geral do modelo](#-visão-geral-do-modelo)
- [Tabelas por área](#-tabelas-por-área)
- [Decisões de projeto](#-decisões-de-projeto)
- [Exemplos de uso](#-exemplos-de-uso)
- [Limitações conhecidas e melhorias futuras](#-limitações-conhecidas-e-melhorias-futuras)
- [Referências](#-referências)
- [Licença](#-licença)
 
---
 
## 🎲 O que o banco armazena
 
| Área | O que cobre |
|---|---|
| **Identidade** | Nome do personagem e do jogador, nível, XP, tendência, inspiração |
| **Aparência e contexto** | Cabelo, olhos, pele, idade, peso, cultura, história, aliados, inimigos, ideais, defeitos, antecedente, idiomas |
| **Raça, classes e subclasses** | Raça, multiclasse e subclasses, com as habilidades de cada uma e o nível em que são obtidas |
| **Atributos e perícias** | Os seis atributos, valores, modificadores, testes de resistência e perícias com proficiência |
| **Combate** | Pontos de vida (atuais, temporários e máximos), testes contra a morte, ataques, tipos de dano e condições ativas |
| **Magia** | Conjurações, lista de magias, magias preparadas e espaços de magia por nível |
| **Inventário** | Moedas (cobre, prata, electro, ouro e platina), itens, quantidade, itens equipados e sintonizados |
| **Equipamento** | Itens especializados em armaduras, armas e escudos |
| **Talentos e resistências** | Talentos, bônus de atributo, resistências e imunidades |
 
---
 
## 📁 Estrutura do repositório
 
```
.
├── README.md                  # Este arquivo
├── ficha_dnd5e_oracle.sql     # Script DDL completo (42 tabelas)
└── docs/
    └── modelo_logico.pdf      # Modelo lógico original (brModelo)
```
 
---
 
## 🚀 Como executar
 
### Requisitos
 
- Oracle Database **23ai ou superior**, porque o script usa o tipo nativo `BOOLEAN`.
- Um esquema **vazio**, pois o script não apaga tabelas existentes.
 
### Opção 1 — Oracle FreeSQL (sem instalar nada)
 
1. Acesse [freesql.com](https://freesql.com) e entre com uma conta Oracle (gratuita).
2. Escolha a versão **23ai** ou **26ai** do banco.
3. Cole o conteúdo de `ficha_dnd5e_oracle.sql` no editor.
4. Execute o script inteiro (*Run Script*).
5. A última consulta do script lista as tabelas criadas. Devem aparecer **42**.
 
### Opção 2 — SQL*Plus, SQLcl ou SQL Developer
 
```sql
@ficha_dnd5e_oracle.sql
```
 
### Recriar o banco do zero
 
Para reexecutar o script em um esquema que já tem as tabelas, apague-as antes. O comando abaixo é do Oracle 23ai e **remove os dados permanentemente**:
 
```sql
DROP TABLE IF EXISTS personagem CASCADE CONSTRAINTS PURGE;
-- repita para as demais tabelas
```
 
---
 
## 🗺️ Visão geral do modelo
 
O modelo lógico é visível no link do brModelo a seguir: [https://app.brmodeloweb.com/publicview/6b1fee3fe2f7deca327211d2]
 

---
 
## 🧩 Tabelas por área
 
### Núcleo do personagem
| Tabela | Descrição |
|---|---|
| `personagem` | Ficha principal. Liga raça, aparência, contexto e inventário (este em relação 1:1) |
| `aparencia` | Características físicas e imagem |
| `contexto` | História, aliados, inimigos, ideais, defeitos e antecedente |
| `idiomas` | Idiomas falados, uma linha por idioma de cada contexto |
| `vida` | Pontos de vida e testes contra a morte |
| `raca` | Raças jogáveis (tamanho e deslocamento base) |
 
### Classes e habilidades
| Tabela | Descrição |
|---|---|
| `classe`, `subclasse` | Classes (com dado de vida) e suas subclasses |
| `habilidade` | Catálogo de habilidades |
| `classe_habilidade`, `subclasse_habilidade` | Habilidades concedidas e o nível mínimo para obtê-las |
| `raca_habilidade` | Habilidades raciais |
| `personagem_classe`, `personagem_subclasse` | Classes e subclasses do personagem, com o nível em cada uma (multiclasse) |
 
### Atributos, perícias, talentos e resistências
| Tabela | Descrição |
|---|---|
| `atributos` | FOR, DES, CON, INT, SAB e CAR |
| `personagem_atributo` | Valor, modificador e teste de resistência de cada atributo |
| `pericias`, `personagem_pericia` | Perícias, cada uma ligada a um atributo, e proficiência do personagem |
| `talento`, `personagem_talento` | Talentos e quem os possui |
| `talento_habilidade`, `atributos_talento` | Habilidades e bônus de atributo concedidos por talentos |
| `resistencias`, `personagem_resistencia` | Resistências e imunidades |
 
### Combate e condições
| Tabela | Descrição |
|---|---|
| `ataque`, `tipo_dano` | Ataques e seus tipos de dano |
| `realiza` | Ataques que o personagem pode executar |
| `arma_ataque` | Ataques possíveis com cada arma |
| `condicao`, `efeitos` | Condições (envenenado, caído etc.) e seus efeitos |
| `personagem_condicao` | Condições ativas, com duração restante e origem |
 
### Magia
| Tabela | Descrição |
|---|---|
| `conjuracao` | Conjuração do personagem: bônus de ataque, CD e habilidade-chave |
| `magia` | Magias, com nível (0 a 9), componentes (V/S/M) e concentração |
| `espacos_magia` | Espaços totais e usados por nível |
| `personagem_conjuracao`, `personagem_magia` | Conjurações do personagem e magias conhecidas ou preparadas |
 
### Inventário e equipamento
| Tabela | Descrição |
|---|---|
| `inventario` | Capacidade de carga e moedas |
| `item` | Catálogo de itens (peso, se é sintonizável) |
| `item_inventario` | Quantidade e se está equipado ou sintonizado |
| `armadura`, `arma`, `escudo` | Dados específicos de cada tipo de equipamento |
 
---
 
## 🛠️ Decisões de projeto
 
| Tema | Decisão |
|---|---|
| **Chaves primárias** | Colunas de identidade (`GENERATED BY DEFAULT ON NULL AS IDENTITY`), com numeração automática |
| **Relações N:M** | Tabelas associativas com PK composta, como `personagem_classe` |
| **Atributos multivalorados** | `idiomas`, `tipo_dano` e `efeitos` usam PK composta (chave do dono + valor) |
| **Exclusão em cascata** | Ao apagar um personagem, suas linhas dependentes (vida, atributos, perícias, magias etc.) são apagadas junto. Tabelas de catálogo, como `raca` e `classe`, não sofrem cascade e ficam protegidas |
| **Inventário 1:1** | `personagem.id_inventario` tem restrição `UNIQUE` |
| **Regras de D&D no banco** | `CHECK` para nível (1–20), valor de atributo (1–30), nível de magia (0–9), testes contra a morte (0–3) e espaços usados ≤ totais |
| **Booleanos** | Tipo nativo `BOOLEAN`, com `DEFAULT FALSE` |
| **Índices** | Criados nas chaves estrangeiras, porque o Oracle não os gera automaticamente |
| **Nomes** | Sem acentos, em minúsculas e com prefixos padronizados (`pk_`, `fk_`, `uq_`, `ck_`, `ix_`) |
| **Peso de item** | `NUMBER(7,2)` em vez de inteiro, porque existem itens com menos de 1 libra |
 
---
 
## 💡 Exemplos de uso
 
### 1. Popular os atributos básicos
 
```sql
INSERT INTO atributos (nome, sigla) VALUES ('Força', 'FOR');
INSERT INTO atributos (nome, sigla) VALUES ('Destreza', 'DES');
INSERT INTO atributos (nome, sigla) VALUES ('Constituição', 'CON');
INSERT INTO atributos (nome, sigla) VALUES ('Inteligência', 'INT');
INSERT INTO atributos (nome, sigla) VALUES ('Sabedoria', 'SAB');
INSERT INTO atributos (nome, sigla) VALUES ('Carisma', 'CAR');
COMMIT;
```
 
### 2. Criar um personagem completo
 
O bloco PL/SQL abaixo cria as tabelas-pai primeiro e depois o personagem. Execute-o depois de popular os atributos.
 
```sql
DECLARE
    v_inventario NUMBER;
    v_aparencia  NUMBER;
    v_contexto   NUMBER;
    v_raca       NUMBER;
    v_classe     NUMBER;
    v_personagem NUMBER;
BEGIN
    INSERT INTO inventario (capacidade, pecas_ouro)
    VALUES (150, 25) RETURNING id_inventario INTO v_inventario;
 
    INSERT INTO aparencia (cor_cabelo, cor_olhos, idade)
    VALUES ('Prateado', 'Verdes', 120) RETURNING id_aparencia INTO v_aparencia;
 
    INSERT INTO contexto (historia, antecedente)
    VALUES ('Deixou a floresta em busca de um antigo artefato.', 'Eremita')
    RETURNING id_contexto INTO v_contexto;
 
    INSERT INTO idiomas (id_contexto, idiomas) VALUES (v_contexto, 'Comum');
    INSERT INTO idiomas (id_contexto, idiomas) VALUES (v_contexto, 'Élfico');
 
    INSERT INTO raca (nome, tamanho, deslocamento_base)
    VALUES ('Elfo', 'Médio', 9) RETURNING id_raca INTO v_raca;
 
    INSERT INTO classe (nome, dado_vida)
    VALUES ('Ladino', 'd8') RETURNING id_classe INTO v_classe;
 
    INSERT INTO personagem (id_inventario, id_raca, id_aparencia, id_contexto,
                            nome_personagem, nome_jogador, nivel, tendencia)
    VALUES (v_inventario, v_raca, v_aparencia, v_contexto,
            'Aelar', 'Maria', 3, 'Neutro e Bom')
    RETURNING id_personagem INTO v_personagem;
 
    INSERT INTO personagem_classe (id_personagem, id_classe, nivel)
    VALUES (v_personagem, v_classe, 3);
 
    INSERT INTO vida (id_personagem, pontos_vida_atuais, pontos_vida_maximo)
    VALUES (v_personagem, 21, 21);
 
    INSERT INTO personagem_atributo (id_personagem, id_atributo, valor, modificador)
    SELECT v_personagem, id_atributo, 16, 3 FROM atributos WHERE sigla = 'DES';
 
    COMMIT;
END;
/
```
 
### 3. Consultar a ficha
 
```sql
SELECT p.nome_personagem,
       p.nome_jogador,
       r.nome  AS raca,
       c.nome  AS classe,
       pc.nivel
FROM   personagem p
JOIN   raca r              ON r.id_raca = p.id_raca
JOIN   personagem_classe pc ON pc.id_personagem = p.id_personagem
JOIN   classe c            ON c.id_classe = pc.id_classe;
```
 
### 4. Atributos de um personagem
 
```sql
SELECT a.sigla, pa.valor, pa.modificador
FROM   personagem_atributo pa
JOIN   atributos a ON a.id_atributo = pa.id_atributo
JOIN   personagem p ON p.id_personagem = pa.id_personagem
WHERE  p.nome_personagem = 'Aelar'
ORDER  BY a.sigla;
```
 
### 5. Testar uma regra de integridade
 
```sql
-- Falha: ouro negativo viola ck_inventario_valores
INSERT INTO inventario (capacidade, pecas_ouro) VALUES (150, -5);
```
 
---
 
## 🔧 Limitações conhecidas e melhorias futuras
 
O código segue fielmente o modelo lógico, que tem pontos a evoluir:
 
- [ ] **Vida:** permite vários registros por personagem. Se for um só, adicionar `UNIQUE (id_personagem)`.
- [ ] **Grupos repetidos em `contexto`:** colunas como `ideais0` a `ideais4` e `inimigos0` a `inimigos2` poderiam virar tabelas próprias, como já foi feito com `idiomas`.
- [ ] **Conjuração e espaços de magia:** guardam dados que variam por personagem (CD, bônus e espaços usados). Se uma mesma linha for compartilhada por dois personagens, eles compartilharão esses valores.
- [ ] **Magia ligada a uma única conjuração:** uma mesma magia precisa ser cadastrada de novo para outra conjuração.
- [ ] **Nível em dois lugares:** `personagem.nivel` e `personagem_classe.nivel` podem divergir. O nível total poderia ser calculado.
- [ ] **Modificadores calculados à mão:** o modificador de atributo (`(valor − 10) / 2`, arredondado para baixo) poderia ser uma coluna virtual ou uma `VIEW`.
- [ ] **Subclasse × classe:** nada impede escolher uma subclasse de uma classe que o personagem não possui.
- [ ] **Especialização de item:** `armadura`, `arma` e `escudo` permitem mais de uma linha por item. Uma restrição `UNIQUE (id_item)` tornaria a relação 1:1.
- [ ] Scripts de carga com dados iniciais (atributos, perícias, condições).
- [ ] Compatibilidade com Oracle 19c, trocando `BOOLEAN` por `NUMBER(1)`.
 
Contribuições são bem-vindas. Abra uma *issue* ou um *pull request*.
 
---
