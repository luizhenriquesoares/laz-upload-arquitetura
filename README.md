# Do upload do LAZ ao link compartilhado

Desenho de solução para o seguinte cenário: um cliente sobe um arquivo `.laz` de 8 a 80 GB, capturado por drone, e um terceiro abre a nuvem de pontos no navegador por um link compartilhado.

Dois trechos mudam de natureza por causa do tamanho do arquivo: o **upload**, que leva horas e vai sofrer quedas de conexão, e a **conversão**, porque o LAZ precisa ser reorganizado antes que um navegador consiga mostrar uma parte dele. Esses dois são os trechos que eu aprofundo. O resto é tratado de forma mais curta.

---

## 1. Arquitetura

![Arquitetura na AWS](docs/arquitetura-aws.png)

**As peças e o papel de cada uma**

| Peça | Responsabilidade |
|---|---|
| Navegador do cliente | Divide o arquivo em partes, envia direto ao S3 e retoma se cair. |
| API Node.js (ECS Fargate) | Só coordena: cria uploads, assina URLs, fecha o upload, cria jobs e links. Os bytes do arquivo nunca passam por ela. |
| RDS PostgreSQL (Multi-AZ) | Fonte da verdade do negócio: projetos, uploads, jobs, links e os estados de cada um. |
| S3 originais | Guarda o LAZ original, privado. |
| SQS + fila de mortas | Gatilho do processamento. Leva só o id do job. |
| Workers (ECS em EC2 com NVMe) | Convertem o LAZ em octree com o PotreeConverter 2. |
| S3 tiles | Guarda a octree: 3 arquivos estáticos por job, imutáveis. |
| CloudFront | Única porta de entrada do terceiro: valida o acesso e serve os tiles com cache. |

**Por onde viajam os dados**

- **Upload (1 a 3):** o cliente pede URLs assinadas à API e envia as partes direto ao S3. A API fecha o upload.
- **Processamento (4 a 9):** a API grava o job no banco e publica o id na fila. Um worker consome, lê o LAZ, grava a octree no S3 e atualiza o estado no banco.
- **Visualização (10 a 12):** o terceiro abre o link no CloudFront, a API valida o token e devolve cookies assinados, e o visor Potree pede só os pedaços visíveis da octree.

**Onde roda:** uma região da AWS na UE. API, banco e workers ficam numa VPC privada em duas zonas de disponibilidade. S3, SQS e CloudFront são serviços gerenciados fora da VPC.

---

## 2. Decisões pelo caminho

### 2.1 Upload (crítico)

**Problema.** A 50 Mbit/s, 80 GB levam cerca de 3,5 horas. A conexão cai e o notebook dorme. Uma requisição única não sobrevive a isso, e passar os bytes pela API faria dela o gargalo.

**Escolha.** Upload em partes direto ao S3 (multipart), com URLs pré-assinadas entregues pela API.

- O JavaScript do navegador lê primeiro o cabeçalho do LAZ e recusa na hora um arquivo inválido.
- Fatia o arquivo em partes de 64 MiB, cerca de 1.200 para 80 GB (o limite é 10.000), sem carregar o arquivo na memória.
- Envia de 4 a 6 partes em paralelo, cada uma com checksum. Uma parte que falha é reenviada sozinha, com espera crescente.
- Cada parte é identificada pelo número dela, não pela URL. Para retomar, a API pergunta ao S3 quais números já chegaram, e o navegador envia só os que faltam.
- Se a aba fechar, o upload continua depois, quando o usuário escolhe o mesmo arquivo de novo. O navegador exige isso por segurança.
- No fim, a API chama `CompleteMultipartUpload`: confere as partes e o tamanho, e no mesmo passo cria o job. Para o código do navegador, eu usaria o Uppy, que já faz S3 multipart com retomada.

**Descartadas.** Upload passando pela API: prende um servidor por horas, e um deploy derruba os envios. Servidor tus próprio: os bytes voltariam a passar por mim. gRPC-Web: sem streaming do cliente no navegador e sem retomada. App de desktop: exige instalação.

**O que sacrifico.** A lógica de retomada fica no cliente. Partes de uploads abandonados precisam de regra de limpeza. E o arquivo só é validado por inteiro depois de chegar.

### 2.2 Conversão (crítico)

**Problema.** O LAZ é comprimido e sequencial: para mostrar um canto do terreno, seria preciso ler o arquivo inteiro. É preciso reorganizar bilhões de pontos numa octree com níveis de detalhe. Isso leva horas, não cabe em memória e pode falhar no meio.

**Escolha.** Fila mais workers em contêiner rodando o PotreeConverter 2.

- **Gatilho:** a API, ao fechar o upload, grava o job como NA FILA no banco e publica o id na SQS.
- **O worker assume** o job com um update condicional (só muda para PROCESSANDO se ainda estiver NA FILA). Uma mensagem duplicada não vira trabalho duplicado.
- **Baixa o LAZ inteiro** para o disco NVMe local, em faixas paralelas. O download leva minutos, e o conversor lê a entrada mais de uma vez.
- **Converte**, sobe a octree para `tiles/{projeto}/{job}/`, marca PRONTO e **só então** apaga a mensagem da fila. Depois limpa o disco.
- **Durante o job,** renova a invisibilidade da mensagem na fila e grava um sinal de vida no banco.
- **Se o worker morrer,** a mensagem reaparece e outro refaz do zero. Até 3 entregas, depois a mensagem vai para a fila de mortas, com alarme. Um arquivo inválido falha de vez, com o motivo gravado.
- **Um reconciliador** republica jobs que ficaram NA FILA sem mensagem, caso a API caia entre gravar no banco e publicar na fila.

**Evidência.** Schütz, Ohrhallinger e Wimmer (2020), *Fast Out-of-Core Octree Generation for Massive Point Clouds*, base do PotreeConverter 2: 17,7 bilhões de pontos, 84 GB em LAZ, convertidos em cerca de 1h15 com 8 núcleos, 32 GB de RAM e SSD NVMe. A saída não é comprimida (no maior teste, cerca de 6 vezes o LAZ). Ou seja, o job cabe numa máquina, e o recurso crítico é o disco.

**Por que NVMe.** Pela minha estimativa, a conversão move mais de 1 TB em disco por job. Num disco de rede no desempenho padrão, só o disco levaria horas. Com NVMe local, o gargalo volta para a CPU. O disco é efêmero, mas isso não importa, porque a entrada e a saída ficam no S3.

**Descartadas.** Converter na API: bloqueia e perde trabalho a cada reinício. Lambda: limite de 15 minutos. Spark ou HDFS: o problema cabe numa máquina, e não há conversor pronto para isso. Fargate para os workers: não tem disco NVMe local. COPC com Untwine: é a alternativa mais forte (um arquivo só, comprimido, interoperável), mas não achei medição publicada nesse tamanho.

**O que sacrifico.** De minutos a horas até a nuvem ficar visível. Armazenamento várias vezes maior que o original. O conversor não tem ponto de retomada, então uma queda perto do fim repete o job inteiro.

#### A octree que o PotreeConverter gera

![Octree em 3D](docs/octree.png)

A octree não é um serviço, é um formato de arquivo. O espaço vira um cubo, e cada cubo se divide em 8 enquanto houver pontos dentro. Cada nível guarda uma amostra da nuvem, com mais detalhe quanto mais fundo. O resultado são 3 arquivos estáticos:

- `metadata.json`: limites da nuvem, número de pontos e atributos.
- `hierarchy.bin`: o índice da árvore. Diz onde está cada nó dentro do `octree.bin`.
- `octree.bin`: os pontos, agrupados por nó.

### 2.3 Entrega ao navegador

**Escolha.** A octree fica no S3, atrás do CloudFront. O visor Potree baixa o `metadata.json`, depois o começo do `hierarchy.bin`, e então pede por faixa de bytes (`Range`) só os nós do `octree.bin` que estão na tela. Primeiro os níveis rasos, depois o detalhe onde a câmera está. Como cada job grava numa pasta nova, os arquivos nunca mudam, e o cache pode durar muito.

**Descartadas.** Servidor de tiles dinâmico, streaming por WebSocket, download do arquivo inteiro.

**O que sacrifico.** Sem servidor no caminho, não há lógica por requisição: o controle de acesso tem que acontecer na borda.

### 2.4 Link compartilhado

**Escolha.** Um token aleatório de 128 bits, guardado no banco só como hash, com validade e revogação. O terceiro abre o link no CloudFront, que manda a validação para a API. A API devolve cookies assinados de curta duração, válidos só para os tiles daquele projeto. Página e tiles ficam no mesmo domínio, então o cookie vale para os dois.

**Descartadas.** Bucket público, URL assinada de longa duração, exigir cadastro do terceiro.

**O que sacrifico.** Um link revogado continua valendo até o cookie expirar (minutos). E quem tem o link, vê: é uma credencial ao portador.

### 2.5 Saber que terminou

**Escolha.** O worker grava o estado no banco. A tela do projeto consulta a API a cada poucos segundos e libera o botão de compartilhar quando o job fica PRONTO. Um e-mail de conclusão complementa.

**Descartado.** WebSocket: é uma atualização por hora, não um fluxo contínuo.

### 2.6 Estados no PostgreSQL

O S3 é a verdade dos bytes, e o PostgreSQL é a verdade do negócio. Toda transição é um update condicional, o que dá idempotência contra mensagens repetidas da fila.

```mermaid
stateDiagram-v2
    direction LR
    state "Upload" as U {
        [*] --> ENVIANDO
        ENVIANDO --> CONCLUIDO: API fecha no S3
        ENVIANDO --> ABANDONADO: 7 dias sem terminar
    }
    state "Job" as J {
        [*] --> NA_FILA
        NA_FILA --> PROCESSANDO: worker assume
        PROCESSANDO --> PRONTO: octree no S3
        PROCESSANDO --> NA_FILA: erro temporário, fila reentrega
        PROCESSANDO --> FALHOU: inválido ou 3 tentativas
    }
    state "Link" as L {
        [*] --> ATIVO
        ATIVO --> REVOGADO: dono corta
        ATIVO --> EXPIRADO: validade
    }
```

O upload CONCLUÍDO cria o job na mesma transação. O job PRONTO libera a criação de links.

---

## 3. Suposições e temas abertos

**O que dei por certo**
- Dezenas de uploads por dia, poucos ao mesmo tempo.
- Navegador moderno, sem instalar nada.
- Esperar de minutos a horas é aceitável, desde que o estado esteja visível.
- A primeira versão é só visualização, sem edição nem medição.
- Um arquivo por projeto, com sistema de coordenadas conhecido.
- AWS como nuvem de referência. As peças têm equivalentes em outras nuvens.

**O que eu perguntaria antes de construir**
- Por quanto tempo guardar o original? É o que mais pesa no custo.
- Revogar um link precisa valer em segundos, ou minutos bastam?
- Há exigência de onde os dados ficam, ou de isolamento entre clientes?
- O cliente vai abrir o resultado em outras ferramentas, como QGIS? Se sim, o COPC ganha força.

**O que faria com mais tempo**
- Converter um arquivo real de 80 GB e medir tempo, memória, disco e tamanho da saída.
- Converter o mesmo arquivo para COPC e comparar.
- Ciclo de vida no S3: abortar uploads incompletos e mover originais antigos para armazenamento mais barato.
- Alarmes para a idade da fila, a fila de mortas e a taxa de falha.
- Para nuvens maiores que uma máquina: dividir a conversão por região e juntar as octrees, como em Martinez-Rubi et al. (2015), *Taming the beast*.

---

## Referências

- M. Schütz, S. Ohrhallinger, M. Wimmer. *Fast Out-of-Core Octree Generation for Massive Point Clouds*. Computer Graphics Forum (Pacific Graphics), 2020.
- O. Martinez-Rubi et al. *Taming the beast: Free and open-source massive point cloud web visualization*. Capturing Reality Forum, 2015.
- M. Schütz. *Potree: Rendering Large Point Clouds in Web Browsers*. Dissertação, TU Wien, 2016.
- PotreeConverter 2 e Potree: https://github.com/potree
- Amazon S3, upload em partes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/mpuoverview.html
