# Do upload do LAZ ao link compartilhado

Um cliente sobe um `.laz` de 8 a 80 GB e um terceiro abre a nuvem de pontos no navegador por um link.

Dois trechos são críticos porque o tamanho muda o problema: **upload** (horas de envio, quedas de conexão) e **conversão** (o LAZ precisa ser reorganizado para o navegador ler só uma parte).

## 1. Arquitetura

![Arquitetura na AWS](docs/arquitetura-aws.png)

- **Upload (1 a 3):** o navegador envia o arquivo em partes direto ao S3. A API só assina URLs e fecha o upload.
- **Processamento (4 a 9):** a API grava o job no PostgreSQL e publica o id na SQS. Um worker converte o LAZ em octree e grava o resultado no S3.
- **Visualização (10 a 12):** o terceiro entra pelo CloudFront, a API valida o link, e o visor Potree pede só os pedaços visíveis.
- **Onde roda:** uma região da AWS na UE. API, banco e workers numa VPC privada em 2 zonas.

## 2. Decisões pelo caminho

### Upload (crítico)
- **Problema:** 80 GB levam horas (cerca de 3,5 h a 50 Mbit/s) e a conexão vai cair no meio. Passar os bytes pela API faria dela o gargalo.
- **Escolha:** S3 multipart com URLs pré-assinadas. Partes de 64 MiB (cerca de 1.200 para 80 GB), 4 a 6 em paralelo, com checksum.
- **Retry:** automático por parte. Para retomar, a API pergunta ao S3 quais partes chegaram e o navegador envia só as que faltam.
- **Fim:** a API chama `CompleteMultipartUpload`, confere partes e tamanho e, na mesma transação, cria o job.
- **Por quê:** uma falha custa uma parte, não o arquivo. A API escala por pedidos pequenos, não por banda.
- **Descartado:** upload pela API, servidor tus próprio, gRPC-Web, app de desktop.
- **Sacrifico:** lógica de retomada no cliente e validação completa só depois do envio.

### Conversão (crítico)
- **Problema:** o LAZ é comprimido e sequencial: para mostrar um canto, seria preciso ler o arquivo todo. Reorganizar bilhões de pontos leva horas e pode falhar no meio.
- **Escolha:** fila SQS + workers (ECS em EC2 com NVMe) rodando o PotreeConverter 2.
- **Fluxo do worker:** assume o job com update condicional, baixa o LAZ para o NVMe, converte, sobe a octree, marca PRONTO e só então apaga a mensagem.
- **Falhas:** se o worker morre, a mensagem reaparece e outro refaz. Até 3 tentativas, depois fila de mortas com alarme. Um reconciliador republica jobs sem mensagem.
- **Evidência:** 84 GB de LAZ em cerca de 1h15 com 8 núcleos e SSD NVMe (Schütz et al., 2020). Cabe numa máquina, e o gargalo é o disco.
- **Por quê:** isola o trabalho pesado, escala pela fila e uma falha de job não derruba o resto.
- **Descartado:** converter na API, Lambda (limite de 15 min), Spark/HDFS, Fargate (sem NVMe), COPC (sem medição publicada nesse tamanho).
- **Sacrifico:** horas de espera, saída várias vezes maior que o original, sem retomada no meio da conversão.

![Octree em 3D](docs/octree.png)

A octree é um formato, não um serviço: 3 arquivos estáticos (`metadata.json`, `hierarchy.bin`, `octree.bin`). Cada cubo se divide em 8 enquanto houver pontos, e cada nível acrescenta detalhe.

### Entrega ao navegador
- **Escolha:** octree no S3 atrás do CloudFront. O Potree lê o metadado, depois o índice, e pede por faixa de bytes só os nós visíveis.
- **Sacrifico:** sem servidor no caminho, o controle de acesso fica na borda.

### Saber que terminou
- **Escolha:** a tela consulta o estado do job na API a cada poucos segundos e libera o compartilhamento quando fica PRONTO. Um e-mail complementa.
- **Descartado:** WebSocket, para uma atualização que acontece uma vez por hora.

### Link compartilhado
- **Escolha:** token de 128 bits guardado como hash, com validade e revogação. A API troca o token por cookies assinados curtos, válidos só para aquele projeto.
- **Sacrifico:** revogar leva alguns minutos, e quem tem o link, vê.

### Estados
O S3 guarda os bytes, e o PostgreSQL guarda o estado do negócio. Toda transição é um update condicional, o que torna mensagens repetidas inofensivas.

![Máquinas de estado](docs/maquinas-de-estado.png)

## 3. Suposições e temas abertos

**Dei por certo:** dezenas de uploads por dia, esperar horas é aceitável se o estado estiver visível, e a v1 é só visualização.

**Perguntaria antes:** por quanto tempo guardar o original? Revogar precisa valer em segundos? Há exigência de onde os dados ficam?

**Com mais tempo:** converter um arquivo real de 80 GB e medir; comparar com COPC; dividir a conversão entre máquinas para nuvens maiores.

## Referências
- Schütz, Ohrhallinger, Wimmer. *Fast Out-of-Core Octree Generation for Massive Point Clouds*. Computer Graphics Forum, 2020.
- Martinez-Rubi et al. *Taming the beast: Free and open-source massive point cloud web visualization*. 2015.
- [Potree e PotreeConverter](https://github.com/potree) · [S3 multipart upload](https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html)
