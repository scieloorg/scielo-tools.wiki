## Antes de começar

Entre com uma conta de administração. O caminho fica em cinco passos, sempre visíveis no topo do manuscrito:

**Front → Body → Back → Validar → Pacote**

Esses cinco nomes não mudam com o idioma. O resto da tela segue o idioma da conta.

Em cada passo há três camadas:

1. O texto de origem, colado ou vindo do DOCX.
2. O XML marcado, proposta do modelo local.
3. Um editor para corrigir antes de seguir.

Três gestos gravam o que está na tela e não chamam o modelo: **Salvar fonte**, **Salvar texto marcado** e **Salvar rascunho**. **Aprovar e continuar** só avança o passo. **Marcar front**, **Marcar corpo** e **Marcar referências** é que pedem a marcação.

A barra de passos deixa abrir qualquer etapa. Ela não volta o fluxo para trás. Para recuar, use **Voltar ao front** ou **Voltar ao corpo**. Esse recuo limpa a validação já feita.

A publicação no site SciELO não sai desta tela. O cartão Publicação avisa que o envio depende de uma configuração que este ambiente não tem.

## Jornada 1 - Artigo completo 

Objetivo: marcar o artigo inteiro, rever o que o modelo deixou em aberto e gerar o pacote.

### 1. Criar o manuscrito

1. Em **Manuscritos**, escolha **Adicionar Manuscrito**.
2. Título: `ric-9999-0001-without-erro`. É o nome do arquivo sem a extensão, o mesmo que o envio em lote grava sozinho.
3. Tipo de artigo: **Artigo original (research-article)**.
4. Idioma original: **Português (pt)**.
5. Versão SPS: `sps-1.10`.
6. Em **DOCX fonte**, escolha `ric-9999-0001-without-erro.docx`.
7. **Salvar**.

<img width="954" height="817" alt="02-criar-titulo" src="https://github.com/user-attachments/assets/b2fb2e2d-20b2-4bb8-ac82-e35a1dddb08b" />


A ferramenta extrai frente, corpo e referências e começa a marcação. Os passos ficam verdes conforme cada parte termina. Com este volume, a espera é de alguns minutos. Não encurte o arquivo para a tela andar mais rápido.

### 2. Front

Abra **Front**.

1. Na aba **Texto fonte**, confira título, autores, resumo, palavras-chave e o histórico (`Received`, `Revision requested`, `Revised`, `Accepted`, `Published`).
2. Se precisar trocar um trecho, edite o texto e use **Salvar fonte**. Para marcar de novo, **Marcar front**.
3. A aba **Texto marcado** mostra o XML da frente. A aba **tags XML** conta as etiquetas.
4. No **Editor do front**, confira título, DOI, autores, resumo, palavras-chave, datas e as contagens: 5 figuras, 4 tabelas, 2 equações, 30 referências.
5. **Salvar rascunho** se alterar um campo.
6. **Aprovar e continuar**.

<img width="954" height="817" alt="03-front" src="https://github.com/user-attachments/assets/383849e4-40bf-4ca7-887e-2b563b2a2a39" />


Nesta marcação o modelo propôs um DOI no prefixo `10.1590`. Troque por um DOI inventado, por exemplo `10.9999/ric.2025.010`, antes de validar. Complete também o que o SPS cobra e o modelo costuma deixar em branco:

- afiliação de cada autor, com instituição, divisão, cidade, estado e país;
- ORCID de cada autor;
- título em inglês;
- volume `12`, número `1`, páginas `10-28`;
- uma nota de editor (`edited-by`);
- uma seção **Disponibilidade de dados** no corpo.

### 3. Corpo e imagens

No passo **Body**:

1. Envie as cinco imagens em **Package images**:
<img width="640" height="400" alt="ric-9999-0001-without-erro-gf01" src="https://github.com/user-attachments/assets/ecc3944e-634e-4c00-bcd7-1754c02dc53f" />
<img width="640" height="400" alt="ric-9999-0001-without-erro-gf02" src="https://github.com/user-attachments/assets/86833bc9-b776-44b2-bf04-1a7119717a16" />
<img width="640" height="400" alt="ric-9999-0001-without-erro-gf03" src="https://github.com/user-attachments/assets/13fae255-9246-4cd3-9ee0-171cd215229a" />
<img width="640" height="400" alt="ric-9999-0001-without-erro-gf04" src="https://github.com/user-attachments/assets/85a65054-dc17-426d-ae85-bc4248cb07ef" />
<img width="640" height="400" alt="ric-9999-0001-without-erro-gf05" src="https://github.com/user-attachments/assets/8c2ad167-8c65-4f6a-9702-a09af3053bce" />


Pode ser no **Salvar fonte**.


2. Em **Imagens enviadas**, cada miniatura tem o nome no pacote. Deixe `ric-9999-0001-without-erro-gf01.jpg`, `ric-9999-0001-without-erro-gf02.jpg`, e assim por diante. **Atualizar** grava o nome. **Remover** tira a imagem.

3. **Marcar corpo** se o texto de origem mudou.

4. No editor, as seções aparecem com os parágrafos. **Adicionar parágrafo** e **Adicionar seção** incluem texto à mão.

5. **Aprovar e continuar**.

Não há botão para baixar só as imagens. A miniatura abre o arquivo. No zip SPS elas saem ao lado do XML, com o nome SPS (`…-gf01.jpg`, `…-gf02.jpg`, até `gf05`). Para ficar só com as figuras, descompacte o zip e separe esses arquivos do `.xml` e do `.pdf`.

### 4. Referências

No passo **Back**, cada obra é um cartão.

1. **Citação mista** é o texto como sai no artigo.
2. **Marcação estruturada (JSON)** é a leitura do modelo. O campo `reftype` diz o tipo.
3. **Re-marcar** pede de novo a marcação daquele cartão. Um cartão novo precisa de **Salvar rascunho** antes.
4. **Adicionar referência** inclui uma citação vazia.
5. **Aprovar e validar** junta frente, corpo e referências e abre **Validar**.

### 5. Validar

1. Leia o XML montado. **Abrir pré-visualização do artigo** mostra o HTML.
2. **Validar pacote SPS**.
3. O status `done` indica que o relatório foi gerado. Não indica que o XML está livre de achados.
4. As abas são `CRITICAL`, `ERROR` e `WARNING`. Cada linha traz o grupo e o conselho (`advice`).
5. **Baixar CSV de validação** guarda a tabela inteira. **Baixar JSON de exceções** só aparece quando a execução do validador gerou exceção.

Depois da revisão descrita na frente, este artigo ficou com **6 CRITICAL** e **49 WARNING**, e sem aba `ERROR`.

<img width="954" height="817" alt="04-validar" src="https://github.com/user-attachments/assets/936a6cb5-9c9f-46d5-9fac-9c950ede249d" />


Os seis críticos pedem `<xref ref-type="aff">` em cada autor. O XML marcado já tem esse vínculo (`rid="aff1"` e os demais). O relatório continua a pedir o vínculo. Trate essa linha como pendência do validador sobre um xref que já está no XML, e confira o `rid` no **Texto marcado**.

Os avisos que permaneceram, entre outros:

- citação mista e citação estruturada divergem em trechos das 30 referências;
- as figuras não têm `<alt-text>`;
- falta a segunda divisão da afiliação (`orgdiv2`);
- o DOI `10.9999/ric.2025.010` não está registrado;
- o fascículo não está registrado num cadastro de periódico, porque o periódico é fictício.

**Confirmar revisão da validação** segue para o pacote mesmo com críticos. A confirmação não apaga o relatório.

### 6. Pacote

1. Deixe marcada a opção de incluir o PDF gerado a partir do XML.
2. **Gerar pacote SPS**.
3. **Baixar pacote SPS** entrega o zip. Dentro dele estão o XML (`9999-0001-ric-12-01-10.xml` neste exemplo), as cinco imagens e o PDF, quando a caixa estava marcada.
4. **Download PDF** e **Download HTML** baixam esses dois arquivos à parte. Os rótulos ficam em inglês mesmo na interface em português.

<img width="954" height="817" alt="05-pacote" src="https://github.com/user-attachments/assets/55e93866-02dd-4423-a1c0-207d1cc06d59" />


O XML também está na caixa de texto de **Validar** e de **Pacote**. Não há um botão só para o XML: ele viaja dentro do zip.

## Jornada 2 Artigo com erros apontados na validação

Use [ric-9999-0001-with-erro.docx](../amostras/ric-9999-0001-with-erro.docx). O título do manuscrito fica `ric-9999-0001-with-erro`. O volume é o mesmo. Três falhas foram deixadas de propósito:

- não há a linha `Accepted` no histórico;
- a Figura 3 é citada e não tem texto de legenda (a linha é só `Figura 3`);
- a referência 17 não tem ano nem páginas: `Oleiro, R. Notas sobre a porosidade do barro de Telha-Nova. Cadernos do Pilão.`

Crie o manuscrito como na jornada 1, aprove frente, corpo e referências sem completar o que ficou em branco, e abra **Validar**.

O relatório deste arquivo ficou com **16 CRITICAL**, **31 ERROR** e **44 WARNING**.

<img width="954" height="817" alt="10-validar-erros" src="https://github.com/user-attachments/assets/251ca64f-2475-475b-93ad-9f78c3fff234" />


A primeira linha crítica é a falha plantada no histórico:

`history — Add <date date-type="accepted"> to <history> — missing`

No mesmo relatório aparecem, porque não foram preenchidos nesta jornada:

- título sem versão em inglês;
- autor sem ORCID e sem vínculo de afiliação;
- artigo de pesquisa sem nota de disponibilidade de dados e sem editor responsável;
- cada `<ref>` sem um `<xref ref-type="bibr">` correspondente.

A aba `ERROR` lista essas referências sem citação no corpo. A referência 17, incompleta no DOCX, entra nessa lista junto com as outras: o relatório acusa a falta do vínculo, não reescreve o ano que o arquivo não trouxe.

Para ler tudo, use **Baixar CSV de validação**. As colunas são `group`, `title`, `parent`, `parent_id`, `parent_article_type`, `item`, `sub_item`, `attribute`, `validation_type`, `response`, `expected_value`, `got_value` e `advice`. `response` é `CRITICAL`, `ERROR` ou `WARNING`.

## Jornada 3 Vários tipos de referência

Use [ric-9999-0001-referencias.docx](../amostras/ric-9999-0001-referencias.docx). O título do manuscrito fica `ric-9999-0001-referencias`. A frente e o corpo são os do artigo completo. Das 30 referências, a maior parte é de periódico. As últimas trazem outros tipos:

| Nº | O que é no texto |
|---|---|
| 24 | Livro |
| 25 | Capítulo de livro |
| 26 | Tese |
| 27 | Página web |
| 28 | Dado de pesquisa |
| 29 | Programa de computador |
| 30 | Trabalho de congresso |

No passo **Back**, abra **Marcação estruturada (JSON)**. O `reftype` que o modelo devolveu nesta rodada foi: 23 `journal`, 2 `book`, 1 `thesis`, 1 `webpage`, 1 `data`, 1 `software`, 1 `confproc`. O capítulo (citação 25) ficou em `book`, com o título do capítulo no texto da citação.

<img width="954" height="817" alt="07-referencias" src="https://github.com/user-attachments/assets/614fd544-ec87-446e-9143-76e918ed8b9b" />
<img width="954" height="817" alt="08-referencia-json" src="https://github.com/user-attachments/assets/125b6069-8e52-4b91-a840-dadd53f2dea6" />
<img width="954" height="817" alt="09-referencia-livro" src="https://github.com/user-attachments/assets/6c5d89a0-4f1b-4185-a095-fc03e26f1206" />


Para incluir mais uma à mão:

1. **Adicionar referência**.
2. Escreva a citação em **Citação mista**.
3. **Salvar rascunho**.
4. **Re-marcar** nesse cartão.
5. Abra o JSON e confira `reftype`. Se o tipo veio errado, corrija o JSON e grave de novo.

Não há uma lista suspensa de tipos. O tipo entra pelo modelo ou pelo JSON.

## Jornada 4 Inclusão manual

Esta jornada não usa DOCX. O texto está nos três arquivos `.txt` da pasta de amostras, no mesmo tamanho do artigo completo. As imagens são as cinco `ric-9999-0001-without-erro-gfNN.png`.

### 1. Criar vazio

1. **Adicionar Manuscrito**.
2. Título: `ric-9999-0001-manual`. Tipo, idioma e versão SPS como no artigo completo.
3. Deixe **DOCX fonte** vazio.
4. **Salvar**.

<img width="1093" height="817" alt="01-criar" src="https://github.com/user-attachments/assets/02ed9d0f-4fce-420a-beb2-75abca7acc5b" />


### 2. Colar o front

1. Abra o arquivo `ric-9999-0001-manual-front.txt`.
2. Copie tudo.
3. No passo **Front**, aba **Texto fonte**, cole no quadro.
4. **Salvar fonte**.
5. **Marcar front** e espere o passo chegar a 100%.
6. No editor, confira um autor. Se o sobrenome ou o ORCID faltarem, complete e use **Salvar rascunho**.
7. **Aprovar e continuar**.

O quadro de texto fonte, depois de colado, é o da 
<img width="954" height="817" alt="03-front" src="https://github.com/user-attachments/assets/2636caba-d39d-4181-a563-b578f9e16aea" />


### 3. Colar o corpo e enviar as imagens

1. Abra `ric-9999-0001-manual-body.txt` e cole em **Texto fonte** do passo **Body**.
2. Em **Package images**, selecione `ric-9999-0001-without-erro-gf01.png`, `ric-9999-0001-without-erro-gf02.png`, `ric-9999-0001-without-erro-gf03.png`, `ric-9999-0001-without-erro-gf04.png` e `ric-9999-0001-without-erro-gf05.png`.
3. **Salvar fonte**.
4. Confira os nomes `ric-9999-0001-without-erro-gf01.jpg` a `ric-9999-0001-without-erro-gf05.jpg`.
5. **Marcar corpo**.
6. Se quiser um parágrafo que não estava no arquivo, **Adicionar parágrafo**, escreva e **Salvar rascunho**.
7. **Aprovar e continuar**.

As imagens ficam como em 
<img width="954" height="817" alt="06-imagens" src="https://github.com/user-attachments/assets/91bcb6fc-ec03-4aea-b0eb-9194ae8f2721" />


### 4. Colar as referências e acrescentar uma

1. Abra `ric-9999-0001-manual-referencias.txt`. São 30 linhas, uma obra por linha, sem o título "Referências".
2. Cole em **Texto fonte** do passo **Back**.
3. **Salvar fonte**.
4. **Marcar referências**.
5. Para uma obra a mais: **Adicionar referência**, escreva a citação, **Salvar rascunho**, **Re-marcar**.
6. **Aprovar e validar**.

Os cartões ficam como em 
<img width="954" height="817" alt="08-referencia-json" src="https://github.com/user-attachments/assets/7da88dc2-dc3c-4524-a88b-b24d6651c20f" />


### 5. Validar e gerar o pacote

Siga os passos 5 e 6 da primeira jornada. O relatório depende do que foi completado no editor. Se a data de aceite, o ORCID ou a disponibilidade de dados faltarem, as linhas correspondentes aparecem como na [segunda jornada](../imagens/pt/10-validar-erros.png).

## 5. Atualização e remarcação

Há três caminhos. Os três usam um manuscrito que já foi marcado.

### Trocar o texto de uma parte

1. Abra **Front**, **Body** ou **Back**.
2. Altere o **Texto fonte**, ou escolha outro DOCX no campo de arquivo daquela parte. O arquivo substitui o texto do quadro nessa parte.
3. **Salvar fonte** e depois **Marcar front**, **Marcar corpo** ou **Marcar referências**.
4. Revise o editor e aprove de novo.
5. Em **Validar**, rode **Validar pacote SPS** outra vez.

### Remarcar uma referência

1. No passo **Back**, edite a **Citação mista**.
2. **Salvar rascunho**.
3. **Re-marcar** naquele cartão.
4. Confira o JSON.

O botão está em 
<img width="954" height="817" alt="07-referencias" src="https://github.com/user-attachments/assets/727db36f-a83f-4bc4-af76-32c0a69123f7" />


### Reenviar o mesmo DOCX

1. **Adicionar Manuscrito** com o mesmo arquivo já usado.
2. A ferramenta reconhece o arquivo, limpa a marcação anterior e marca de novo. A mensagem fala em manuscrito remarcado, não em um segundo manuscrito.
3. Um DOCX diferente cria outro manuscrito.

**Voltar ao front** e **Voltar ao corpo** recuam o estado e apagam a validação. Clicar só em **Front** ou **Body** na barra não faz isso.

## Como obter os resultados

### Validação SPS

Na etapa **Validar**, o relatório está nas abas e em **Baixar CSV de validação**. Exceções de execução, quando existem, saem em **Baixar JSON de exceções**.

O mesmo zip pode ser revalidado no menu **Validar SPS**, pelo botão de revalidar da linha.

### Somente as imagens

Não há download só de imagens.

1. No passo **Body**, a miniatura abre o arquivo guardado. O nome no pacote é o campo **Nome da imagem no pacote**.
2. No zip SPS, as imagens estão ao lado do XML. Neste artigo elas se chamam `9999-0001-ric-12-01-10-gf01.jpg` até `gf05.jpg`. Separe esses arquivos do `.xml` e do `.pdf`.

### Documentos do artigo

| O que | Onde |
|---|---|
| XML montado | Caixa de texto em **Validar** e em **Pacote**, e o `.xml` dentro do zip |
| Pacote SPS | **Baixar pacote SPS** |
| PDF | **Download PDF**, e também dentro do zip se a caixa de incluir PDF estava marcada |
| HTML | **Download HTML** e **Abrir pré-visualização do artigo** |

HTML e PDF aparecem depois que a geração termina. Se o botão ainda não está na tela, espere o passo **Pacote** chegar a 100% ou use **Gerar pacote SPS**.
