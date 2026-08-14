# 📝 Resposta do Laboratório: A Wiki Perdida dos Arquivos Corporativos

> Preencha este arquivo com a sua proposta de solução.
>
> Sua resposta deve explicar como transformar os documentos brutos da pasta `raw/` em uma Wiki Corporativa Inteligente, pesquisável e segura usando apenas serviços da AWS.

---

## 👤 Identificação

**Nome:**
Preencha aqui

**Data:**
Preencha aqui

**Link do repositório:**
Preencha aqui

---

# ✅ Quest 1: O Mapa dos Arquivos Perdidos

## 1.1 Formatos encontrados na pasta `raw/`

**Sua resposta:**

```md
- .pdf (ata de reunião, 5 páginas): nasce digital — o texto já está embutido no PDF (não é uma imagem escaneada). Dá para extrair diretamente com Amazon Textract (ou mesmo um parser de PDF simples), sem depender de OCR pesado. É o formato mais "amigável" dos três.

- .jpg/.png (folha digitalizada com anotações à mão): não nasce digital — é puramente imagem. Precisa obrigatoriamente de OCR (Amazon Textract) para virar texto pesquisável. Como tem anotações manuscritas, parte do conteúdo pode vir com confiança (confidence score) mais baixa, exigindo tratamento especial (ex: sinalizar para revisão humana).

- .csv (exportação do CRM, dezenove colunas, centenas de linhas): nasce digital e já é estruturado — não precisa de OCR nem de extração de texto corrido. O desafio aqui não é "ler o texto", é transformar dados tabulares em algo consultável em linguagem natural (cada linha vira, na prática, um "documento" sobre uma oportunidade comercial).
```

---

## 1.2 Principais desafios encontrados

**Sua resposta:**

```md
- Os três arquivos estão soltos no mesmo diretório, sem subpasta e sem padrão de nome — não dá para decidir o tipo de processamento só pelo nome do arquivo; é preciso inspecionar a extensão e o conteúdo.
- A folha escaneada tem anotações manuscritas, que o OCR tradicional erra com mais frequência do que texto impresso — isso pode gerar metadados incorretos se não houver um controle de confiança.
- A ata em PDF traz texto corrido, sem uma estrutura explícita de "data", "participantes" ou "decisões" — essas informações estão implícitas no texto e precisam ser inferidas (não são campos, são frases).
- O CSV tem uma estrutura totalmente diferente dos outros dois: é tabular, não narrativo. Tratar as 19 colunas como um "bloco de texto único" perderia a granularidade — cada linha/oportunidade merece ser um item pesquisável separado.
- Três formatos, três formas de errar: falha de OCR na imagem, falha de parsing no PDF (se tiver algo fora do padrão), e falha de mapeamento de coluna no CSV. A solução não pode tratar os três com o mesmo pipeline sem ramificação.
```

---

## 1.3 Informações importantes a serem extraídas

**Sua resposta:**

```md
- Tipo de documento (ata, formulário/anotação, registro de CRM)
- Data do documento (ou da oportunidade, no caso do CSV)
- Participantes / responsáveis envolvidos
- Tema ou projeto principal mencionado
- Decisões tomadas e próximos passos (quando aplicável — ata e anotação)
- Para o CSV: nome da oportunidade, estágio no funil, valor, responsável comercial, data de criação/fechamento
- Nível de confidencialidade sugerido (ex: ata de decisão estratégica vs. registro comercial rotineiro)
- Caminho/chave do arquivo original no S3, para rastreabilidade
```

---

## 1.4 Estratégia de classificação inicial

**Sua resposta:**

```md
Sem depender de subpastas, a classificação acontece em duas camadas:

1. Classificação por extensão/MIME type, feita por uma função Lambda no momento em que o arquivo chega ao S3 (evento s3:ObjectCreated). Isso já separa os três casos técnicos: .pdf, .jpg/.png, .csv, e decide qual "trilha" de processamento cada um segue (Textract vs. parser de CSV).

2. Classificação semântica, feita depois da extração de texto, usando o Amazon Bedrock: o modelo lê o texto já extraído e classifica o documento por tipo de conteúdo (ex: "ata de reunião", "registro comercial", "anotação avulsa") e por tema. Essa segunda camada é o que realmente resolve o problema de "tudo solto no mesmo diretório" — a organização passa a ser por metadado, não por posição no filesystem.
```

---

# ✅ Quest 2: O Portal de Entrada na AWS

## 2.1 Armazenamento dos arquivos brutos

**Sua resposta:**

```md
Os arquivos de raw/ são enviados para um bucket S3 dedicado (ex: empresa-wiki-raw), usando upload direto (console, CLI ou um pequeno script) ou, futuramente, um formulário de ingestão.

- Amazon S3: armazenamento primário dos arquivos originais, com Server-Side Encryption habilitado.
- AWS KMS: gerencia as chaves de criptografia do bucket, garantindo que os documentos (alguns potencialmente sensíveis, como atas de decisão) fiquem protegidos em repouso.
- AWS IAM: roles com permissão mínima — quem faz upload só tem PutObject nesse bucket específico; os processos automatizados (Lambda/Step Functions) têm GetObject restrito ao prefixo relevante.
- Amazon S3 Versioning: ativado para o bucket, garantindo que qualquer sobrescrita acidental preserve a versão anterior.
- Amazon S3 Lifecycle: documentos originais migram para S3 Glacier após um período sem acesso (ex: 90 dias), reduzindo custo de armazenamento de longo prazo sem perder o arquivo.
```

---

## 2.2 Preservação dos arquivos originais

**Sua resposta:**

```md
A pasta raw/ nunca é alterada diretamente — o fluxo sempre parte de uma cópia para o bucket de ingestão no S3. A partir daí:

- Cada objeto recebe uma chave (key) imutável no S3 e o Versioning impede que uma nova versão apague a anterior.
- No upload, é calculado um checksum (o próprio S3 já suporta verificação de integridade via ETag/Content-MD5) e esse hash é gravado como metadado do objeto.
- Todo o pipeline de processamento (Textract, parsing, metadados) referencia sempre a chave S3 original — nunca copia o conteúdo para fora sem manter esse ponteiro. Isso garante que, quando a Wiki responder uma pergunta, ela consiga apontar de volta exatamente para o arquivo-fonte no S3.
```

---

## 2.3 Extração de texto dos documentos

**Sua resposta:**

```md
O roteamento é feito por AWS Step Functions, com um estado de decisão logo no início que verifica a extensão do arquivo:

- PDF digital (ata): Amazon Textract (StartDocumentTextDetection) extrai o texto diretamente. Como o PDF já nasce digital, a extração tende a ter alta confiança. Se alguma página do PDF for na verdade uma imagem embutida, o próprio Textract já lida com isso via OCR, sem precisar de um pipeline separado.

- Imagem escaneada com anotações manuscritas: também vai para o Amazon Textract, mas usando a detecção de texto manuscrito. Os blocos de texto retornam com um confidence score — blocos abaixo de um limiar definido (ex: 70%) são marcados para revisão humana em vez de entrarem direto na base.

- CSV do CRM: não precisa de OCR. Um AWS Lambda faz o parsing direto (biblioteca csv), valida as 19 colunas contra um schema esperado, e converte cada linha em um registro estruturado — que depois vira um "documento lógico" pesquisável (ex: "Oportunidade X, cliente Y, estágio Z, responsável W, valor V").

- Orquestração: AWS Step Functions coordena as três trilhas, cada uma disparando o Lambda ou o Textract apropriado, e escreve o texto extraído (ou os registros do CSV já normalizados) de volta no S3, em um bucket separado (ex: empresa-wiki-processado).

- Amazon CloudWatch recebe logs de cada etapa (o que foi extraído, quanto tempo levou, se houve erro), permitindo acompanhar o pipeline fim a fim.
```

---

## 2.4 Tratamento de falhas

**Sua resposta:**

```md
- Cada estado do Step Functions tem configuração de Retry (para falhas transitórias, como throttling do Textract) e Catch (para falhas definitivas).
- Falhas definitivas são enviadas para uma fila SQS de dead-letter, com o object key do arquivo que falhou e a mensagem de erro — permitindo reprocessamento manual ou automático depois.
- CloudWatch Alarms disparam quando a taxa de erro do pipeline ultrapassa um limite (ex: mais de 5% dos documentos falhando em um dia), notificando a equipe via SNS.
- Todo erro é logado com contexto suficiente para diagnóstico: qual arquivo, qual etapa do Step Functions, qual serviço da AWS retornou o erro e a mensagem original.
```

---

# ✅ Quest 3: A Relíquia dos Metadados

## 3.1 Padronização dos textos processados

**Sua resposta:**

```md
Depois da extração, o texto passa por uma etapa de limpeza antes de ser considerado "pronto para consulta":

- Normalização de encoding (garantir UTF-8 em tudo).
- Remoção de caracteres de controle e espaços/quebras de linha redundantes que o OCR costuma gerar.
- Para a imagem escaneada, os trechos marcados com baixa confiança pelo Textract ficam sinalizados no texto (ex: um campo metadata.baixa_confianca=true), para não serem tratados com o mesmo peso do texto de alta confiança nas respostas da IA.
- Para o CSV, cada linha é transformada em uma frase legível (ex: concatenando os campos relevantes em uma descrição textual), para que o mesmo pipeline de indexação semântica funcione tanto para texto corrido quanto para dados tabulares.
```

---

## 3.2 Metadados propostos

| Metadado | Por que ele é importante? |
|---|---|
| Nome do documento | Identifica o arquivo de forma legível para quem consulta a Wiki e para auditoria. |
| Tipo do documento | Permite filtrar buscas (ex: "mostre só atas") e aplicar regras diferentes de confiabilidade por tipo. |
| Data identificada | Dá contexto temporal às respostas — essencial para perguntas como "qual foi a última decisão sobre X". |
| Tema principal | Agrupa documentos relacionados mesmo vindos de formatos diferentes (ex: uma ata e uma linha do CRM sobre o mesmo projeto). |
| Participantes | Permite responder "quem estava envolvido em X" e rastrear responsabilidades. |
| Decisões tomadas | É o núcleo do valor da Wiki — a informação que as pessoas mais buscam. |
| Responsáveis | Direciona quem procurar para mais detalhes ou cobrar um andamento. |
| Próximos passos | Transforma a Wiki em ferramenta de acompanhamento, não só de consulta histórica. |
| Nível de confidencialidade | Base para controle de acesso — nem todo documento deve ser visível a todos os usuários. |
| Caminho do arquivo original | Garante a rastreabilidade entre a resposta da IA e a fonte real no S3 (auditável e verificável). |
| Confiança da extração (OCR) | Sinaliza quando uma resposta se baseia em texto de baixa confiança (ex: manuscrito), para o usuário calibrar a confiança na resposta. |

---

## 3.3 Uso de IA para enriquecimento dos documentos

**Sua resposta:**

```md
Depois que o texto bruto está disponível (seja da ata, da imagem OCRizada ou da linha do CSV convertida em frase), o Amazon Bedrock é chamado com um prompt estruturado pedindo para retornar, em JSON, os campos definidos na tabela de metadados: tema, decisões, responsáveis, próximos passos, data e uma sugestão de nível de confidencialidade.

Isso resolve o problema de que nenhum dos três formatos tem esses campos de forma explícita — a ata tem texto corrido, a imagem tem anotações soltas, e o CSV tem colunas que não mapeiam 1:1 para "decisão" ou "próximos passos". O modelo de linguagem interpreta o conteúdo e preenche essa estrutura de forma consistente entre os três tipos de arquivo, que é exatamente o que permite depois pesquisar tudo junto na Wiki.

A saída do Bedrock é validada (schema JSON) antes de ser gravada — se o modelo retornar algo fora do formato esperado, o item é marcado para revisão humana em vez de entrar direto na base.
```

---

## 3.4 Armazenamento dos metadados

**Sua resposta:**

```md
- Amazon DynamoDB armazena os metadados estruturados: partition key = document_id (gerado a partir da chave S3), atributos = todos os campos da tabela de metadados, mais um ponteiro para a chave S3 do arquivo original e para a chave S3 do texto já extraído/limpo.
- AWS Glue Data Catalog é usado opcionalmente para permitir consultas analíticas via Amazon Athena sobre os metadados (ex: "quantos documentos por tipo/mês"), sem impactar a base operacional do DynamoDB.
- O Amazon Bedrock Knowledge Bases, na Quest 4, referencia esses mesmos documentos processados no S3 para gerar os embeddings — o DynamoDB fica como a camada de metadados "de negócio", separada da camada vetorial, o que facilita auditoria e trocas futuras de motor de busca semântica sem perder os metadados.
```

---

# ✅ Quest 4: O Oráculo da Wiki Inteligente

## 4.1 Estratégia de indexação

**Sua resposta:**

```md
Os textos processados (ata, OCR da imagem, e as frases geradas a partir do CSV) são divididos em chunks menores — na prática, usando o chunking automático do Amazon Bedrock Knowledge Bases (ex: ~300-500 tokens por chunk, com sobreposição para não cortar uma decisão no meio de duas partes). Cada chunk mantém uma referência ao document_id no DynamoDB, para que a resposta final sempre consiga apontar de volta ao documento e à seção específica de onde a informação veio.
```

---

## 4.2 Busca semântica e base vetorial

**Sua resposta:**

```md
O Amazon Bedrock Knowledge Bases gerencia o ciclo completo: lê os documentos processados no S3, gera embeddings usando um modelo de embeddings do Bedrock (ex: Titan Embeddings), e armazena os vetores no Amazon OpenSearch Serverless, que funciona como base vetorial gerenciada (sem precisar administrar cluster). Essa combinação evita ter que implementar manualmente geração de embeddings e busca por similaridade — o serviço já resolve indexação, atualização incremental e busca.
```

---

## 4.3 Geração de respostas com IA

**Sua resposta:**

```md
1. O usuário faz uma pergunta em linguagem natural através da interface de consulta (ex: "qual foi a decisão sobre o projeto X").
2. A pergunta chega via API Gateway a uma função Lambda, que repassa a consulta ao Amazon Bedrock Knowledge Bases usando a operação de retrieve-and-generate.
3. O Knowledge Bases busca os chunks mais relevantes na base vetorial (OpenSearch Serverless) por similaridade semântica com a pergunta.
4. O Amazon Bedrock (modelo de linguagem) recebe esses chunks como contexto e gera uma resposta em linguagem natural, fundamentada apenas no que foi recuperado — não em conhecimento genérico do modelo.
5. A resposta retorna citando as fontes: usando o document_id de cada chunk, a Lambda busca no DynamoDB o nome do documento e a chave S3 original, e devolve isso junto da resposta, para o usuário poder abrir o documento-fonte.
```

---

## 4.4 Interface de consulta

**Sua resposta:**

```md
Para uma primeira versão, a interface seria uma aplicação simples via AWS Amplify (frontend) + Amazon API Gateway + AWS Lambda (backend), com autenticação de usuários via Amazon Cognito — garantindo que só pessoas autorizadas da empresa acessem a Wiki.

Como evolução, o Amazon Q Business é uma opção mais pronta: já oferece interface de chat corporativo e integra diretamente com fontes de dados como o S3 e o Bedrock Knowledge Bases, reduzindo o esforço de construir e manter um frontend próprio.
```

---

## 4.5 Segurança, auditoria e monitoramento

**Sua resposta:**

```md
- AWS IAM: roles distintas para ingestão, processamento e consulta, cada uma com o menor privilégio necessário.
- AWS KMS: criptografia em repouso para os buckets S3 (originais e processados) e para a tabela DynamoDB.
- Amazon Cognito: autenticação de usuários finais da Wiki, com possibilidade de grupos por departamento para controle de acesso por nível de confidencialidade.
- AWS CloudTrail: audita todas as chamadas de API feitas na conta (quem acessou o quê, quando), essencial para documentos sensíveis como atas de decisão.
- Amazon CloudWatch: monitora erros e latência do pipeline de processamento e das consultas à Wiki, com alarmes para falhas recorrentes.
- Amazon Macie: varre os buckets S3 em busca de dados sensíveis (ex: dados pessoais em anotações manuscritas ou no CRM) que possam exigir tratamento adicional de privacidade.
- AWS Cost Explorer: acompanha o custo do pipeline, já que Textract e Bedrock cobram por página/token processado — importante para não ter surpresas de custo conforme o volume de documentos cresce.
```

---

# 🧩 Arquitetura Final da Solução

## 1. Visão geral

**Sua resposta:**

```md
A solução transforma um diretório raw/ com três formatos incompatíveis entre si (PDF digital, imagem escaneada com anotações manuscritas e CSV tabular) em uma base única, pesquisável em linguagem natural. Cada formato segue uma trilha de extração específica (Textract para os dois primeiros, parsing direto para o CSV), mas todos convergem para um mesmo modelo de metadados e uma mesma base vetorial no Bedrock Knowledge Bases — o que permite que uma única pergunta do usuário retorne uma resposta que pode ter vindo de qualquer um dos três formatos originais, sempre citando o documento-fonte.
```

---

## 2. Serviços AWS utilizados

| Serviço AWS | Papel na solução |
|---|---|
| Amazon S3 | Armazena os arquivos originais (raw) e os textos processados, com versionamento e criptografia. |
| Amazon Textract | Extrai texto do PDF da ata e faz OCR (incluindo texto manuscrito) da imagem escaneada. |
| Amazon Bedrock | Enriquece os documentos extraindo metadados (tema, decisões, responsáveis) e gera as respostas finais em linguagem natural. |
| Amazon Bedrock Knowledge Bases | Gerencia chunking, embeddings e a integração com a base vetorial para busca semântica. |
| AWS Lambda | Executa o parsing do CSV, o roteamento inicial por tipo de arquivo e a lógica de consulta via API. |
| AWS Step Functions | Orquestra o pipeline de ingestão, decidindo qual trilha de processamento cada arquivo segue. |
| Amazon CloudWatch | Centraliza logs e alarmes de todo o pipeline e da API de consulta. |
| AWS IAM | Define permissões mínimas para cada componente (ingestão, processamento, consulta). |
| AWS KMS | Criptografa os dados em repouso nos buckets S3 e na tabela DynamoDB. |
| Amazon DynamoDB | Armazena os metadados estruturados de cada documento, com ponteiro para o arquivo original. |
| Amazon OpenSearch Serverless | Base vetorial usada pelo Bedrock Knowledge Bases para busca por similaridade semântica. |
| Amazon Cognito | Autentica os usuários que acessam a interface da Wiki. |
| Amazon API Gateway | Expõe a API de consulta usada pela interface da Wiki. |

---

## 3. Fluxo de dados de ponta a ponta

**Sua resposta:**

```md
1. Arquivos estão inicialmente na pasta raw/ (PDF, imagem, CSV).
2. Arquivos são copiados para um bucket S3 de ingestão, com versionamento e criptografia ativados.
3. O evento de upload dispara uma execução do Step Functions, que decide a trilha de processamento por extensão de arquivo.
4. PDF e imagem passam pelo Amazon Textract; o CSV é processado diretamente por um Lambda de parsing.
5. O texto extraído (ou os registros do CSV convertidos em frases) é limpo, normalizado e salvo em um bucket S3 de processados.
6. O Amazon Bedrock lê o texto processado e gera os metadados estruturados, salvos no Amazon DynamoDB junto com o ponteiro para o arquivo original.
7. O Amazon Bedrock Knowledge Bases indexa o conteúdo processado, gerando embeddings e armazenando-os no Amazon OpenSearch Serverless.
8. O usuário pergunta algo na interface da Wiki, autenticado via Cognito.
9. A pergunta passa por API Gateway → Lambda → Bedrock Knowledge Bases, que recupera os trechos relevantes e gera uma resposta citando os documentos de origem (usando os metadados do DynamoDB).
```

---

## 4. Diagrama textual da arquitetura

**Sua resposta:**

```md
raw/ (PDF, imagem, CSV)
   │
   ▼
Amazon S3 (bucket de ingestão, versionado + KMS)
   │
   ▼
AWS Step Functions (roteamento por tipo de arquivo)
   ├── PDF/imagem → Amazon Textract → texto extraído
   └── CSV → AWS Lambda (parser) → registros normalizados
   │
   ▼
Amazon S3 (bucket de processados) + limpeza/normalização
   │
   ▼
Amazon Bedrock (extração de metadados) → Amazon DynamoDB
   │
   ▼
Amazon Bedrock Knowledge Bases (chunking + embeddings)
   │
   ▼
Amazon OpenSearch Serverless (base vetorial)
   │
   ▼
Amazon API Gateway + AWS Lambda + Amazon Cognito (interface de consulta)
   │
   ▼
Usuário final (pergunta em linguagem natural → resposta com citação da fonte)
```

---

## 5. Riscos e limitações

**Sua resposta:**

```md
- A imagem escaneada com anotações manuscritas pode gerar erros de OCR que se propagam para os metadados e, na pior hipótese, para a resposta final — por isso o controle de confiança do Textract e a sinalização de baixa confiança são essenciais.
- Custos crescem com o volume: Textract cobra por página processada e Bedrock cobra por token — em escala, isso exige monitoramento contínuo via Cost Explorer.
- Metadados inferidos por IA (tema, decisões, responsáveis) podem conter erros de interpretação e, dependendo da criticidade do documento, precisam de validação humana antes de serem tratados como definitivos.
- O CSV, por ser estruturado, corre o risco de ser "achatado" demais em frases genéricas se a conversão para texto não for bem desenhada — perdendo precisão numérica (ex: valores exatos de oportunidades).
- Respostas geradas pela IA sempre devem citar o documento de origem; sem essa citação, a Wiki perde a rastreabilidade que é o ponto central da proposta.
```

---

## 6. Melhorias futuras

**Sua resposta:**

```md
- Automatizar a ingestão com um endpoint ou pasta monitorada, para que novos arquivos entrem no pipeline sem intervenção manual.
- Adicionar um passo de classificação de confidencialidade automática, integrado ao Cognito, para restringir a visibilidade de documentos sensíveis por grupo/departamento.
- Criar um dashboard (ex: com Amazon QuickSight sobre o DynamoDB/Glue) mostrando decisões e próximos passos em aberto, extraídos automaticamente das atas.
- Gerar alertas automáticos (via Amazon EventBridge + SNS) quando um "próximo passo" identificado pela IA estiver perto do prazo ou sem responsável definido.
- Expandir a extração de metadados do CRM para cruzar automaticamente com atas que mencionem os mesmos projetos/clientes, unindo os dois mundos (comercial e institucional) na busca.
```

---

# 🧠 Checklist Final

- [x] Como transformar documentos escaneados em texto? → Amazon Textract com OCR e tratamento de confiança para manuscritos.
- [x] Como lidar com diferentes formatos dentro da mesma pasta `raw/`? → Roteamento por Step Functions com base na extensão do arquivo.
- [x] Como armazenar os documentos originais? → Amazon S3 com versionamento e KMS, nunca alterando raw/ diretamente.
- [x] Como preservar a rastreabilidade entre resposta e documento fonte? → Ponteiro S3 + document_id no DynamoDB, propagado até a resposta final.
- [x] Como organizar metadados? → Amazon DynamoDB, com esquema padronizado gerado via Amazon Bedrock.
- [x] Como criar busca semântica? → Amazon Bedrock Knowledge Bases + Amazon OpenSearch Serverless.
- [x] Como usar Amazon Bedrock na solução? → Extração de metadados, geração de embeddings e geração de respostas.
- [x] Como proteger documentos sensíveis? → IAM, KMS, Cognito e Macie, com nível de confidencialidade como metadado.
- [x] Como monitorar falhas? → CloudWatch + CloudTrail + fila de dead-letter no SQS.
- [x] Como a empresa usaria essa Wiki no dia a dia? → Perguntando em linguagem natural via interface autenticada, recebendo respostas com citação do documento original.

---

# 🏁 Conclusão

**Sua resposta:**

```md
Esta proposta resolve o problema real de documentos comerciais espalhados em formatos incompatíveis, sem exigir que a empresa mude a forma como esses arquivos são gerados. Em vez de forçar um único processo para os três formatos, a arquitetura reconhece as diferenças entre eles logo na entrada — PDF digital, imagem escaneada e CSV estruturado — e usa o serviço certo da AWS para cada um, convergindo tudo para um modelo comum de metadados e uma única base de busca semântica.

O ponto mais importante da proposta não é a lista de serviços, e sim a rastreabilidade: toda resposta gerada pela Wiki aponta de volta ao documento original no S3, o que dá confiança para o time usar essa ferramenta em decisões reais, e não só como um mecanismo de busca genérico. É uma base que pode começar pequena — com os três arquivos deste desafio — e crescer de forma automatizada conforme mais documentos entram no acervo.
```
