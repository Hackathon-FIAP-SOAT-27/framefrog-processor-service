# framefrog-processor-service

Worker do FrameFrog. Consome os vídeos recebidos da fila, extrai os frames com **FFmpeg**
(1 frame por segundo em PNG, como o protótipo original), gera o `.zip`, grava no S3 e publica
o resultado. Vários pods processam vídeos ao mesmo tempo (RF-01).

> **Status:** repositório inicializado. Código será gerado na Construction (AI-DLC).
> Detalhes marcados como *proposta* serão confirmados na Inception.
> Documentação geral: [framefrog-docs](https://github.com/Hackathon-FIAP-SOAT-27/framefrog-docs).

## Responsabilidades

- Consumir `VideoReceived` da fila SQS do processor (long polling).
- Validar o arquivo pelo conteúdo real com `ffprobe` (aceita qualquer formato de vídeo reconhecido).
- Extrair os frames (`fps` configurável por variável de ambiente; padrão `1`, PNG).
- Gerar o zip e gravá-lo no S3 com **chave determinística** (`zips/{userId}/{videoId}.zip`),
  o que torna o processamento idempotente.
- Publicar `VideoProcessingStarted`, `VideoProcessingCompleted` ou `VideoProcessingFailed` no SNS.
- Respeitar o tempo máximo de processamento e o teto técnico de 50 GB.

## Arquitetura

```mermaid
sequenceDiagram
  participant Q as SQS processor (+DLQ)
  participant P as processor-service
  participant S3 as S3
  participant SNS as SNS
  Q->>P: VideoReceived
  P->>SNS: VideoProcessingStarted
  P->>S3: lê o vídeo
  P->>P: ffprobe + ffmpeg (fps=1, PNG)
  P->>S3: grava zip (chave determinística)
  P->>SNS: VideoProcessingCompleted / Failed
  P->>Q: remove a mensagem (só no fim)
```

Concorrência e escala:

- **Competing consumers**: cada mensagem vai para um único pod; pods novos começam a consumir
  sozinhos.
- **HPA por CPU** e nós **Spot** provisionados pelo **Karpenter**.
- Mensagens longas têm o *visibility timeout* estendido periodicamente (heartbeat). Se o pod
  morrer (ex.: interrupção Spot), a mensagem volta à fila; após N tentativas vai para a DLQ.

### Estrutura de pacotes (hexagonal, obrigatória)

```text
com.fiap.soat.framefrog.processor
├── domain/              # ProcessingJob, FrameExtractionSettings, ProcessingResult, falhas recuperáveis/não recuperáveis
├── application/
│   ├── port/in/         # ProcessVideoUseCase
│   ├── port/out/        # VideoSourcePort, FrameExtractorPort, ArchivePort, ResultStoragePort, EventPublisherPort
│   └── usecase/
├── adapter/
│   ├── in/messaging/    # Consumidor SQS
│   ├── out/ffmpeg/      # Execução controlada de ffprobe/ffmpeg
│   ├── out/storage/     # S3 (leitura e upload multipart do zip)
│   └── out/messaging/   # Publicação SNS
└── config/
```

Sem banco de dados (stateless).

## Segurança do processamento

O serviço processa arquivos enviados por usuários, então é tratado como zona de risco:

- FFmpeg com **lista restrita de protocolos** (sem `http`, `concat`, playlists externas),
  evitando SSRF e leitura de arquivos locais.
- Container sem root, sistema de arquivos somente leitura com `emptyDir` para temporários,
  limites de CPU, memória, disco e tempo.
- Erros detalhados do FFmpeg ficam só nos logs; o usuário recebe uma mensagem genérica.
- Acesso ao S3 restrito ao prefixo de vídeos (leitura) e de zips (escrita), via IRSA/Pod Identity.

*Proposta em aberto:* para arquivos de até 50 GB, ler o vídeo em streaming do S3 ou baixar para
um volume efêmero grande — decisão no Application Design.

## Stack

Java 21, Spring Boot 4, Gradle, FFmpeg/ffprobe na imagem, AWS SDK v2 (S3, SQS, SNS),
OpenTelemetry, Micrometer/Prometheus.

## Testes

Cobertura ≥ 80%. Unitários, integração com Testcontainers (LocalStack + FFmpeg real com
vídeos curtos de fixture), BDD (Cucumber), contrato de eventos (Spring Cloud Contract),
ArchUnit e PIT. Casos obrigatórios: arquivo que não é vídeo, vídeo corrompido, mensagem
duplicada, timeout.

## CI/CD

PR: build, testes, cobertura, SonarCloud, CodeQL, Dependency-Check, Gitleaks.
`master`: imagem multi-stage → Trivy → SBOM → Cosign → ECR → deploy no EKS.
