Abaixo está a análise técnica e de UX do requisito, estruturada para orientar as decisões de arquitetura Front-End, o alinhamento de contratos com o Back-End e a mitigação de riscos antes do início do desenvolvimento.

---

## `analise_de_risco`: Pontos Cegos do Requisito

* **Ausência de Geolocalização para o "Ponto" do Roteiro:** A descrição cita adicionar *"um novo ponto na visualização histórica do roteiro nômade"*, mas a regra especifica apenas a extração de **dia e hora**. Um ponto em um roteiro de viagem normalmente exige localização (latitude/longitude, cidade ou país). O requisito não define se a coordenada GPS também será extraída (via EXIF/OCR), se herdará o local do registro anterior ou se o ponto ficará "sem localização".
* **Mecanismo de Extração Indefinido (EXIF vs. OCR/IA):** Não está claro de onde vêm o dia e a hora.
  * *Se for apenas EXIF:* Fotos baixadas de redes sociais, enviadas via WhatsApp ou capturas de tela (prints) têm seus metadados removidos automaticamente.
  * *Se for OCR/Visão Computacional:* Exige processamento assíncrono pesado, possui margem de erro e pode retornar múltiplas datas em uma mesma imagem (ex: foto de um cartão de embarque ou reserva de hotel com data de emissão, ida e volta).
* **Gestão de Fuso Horário (Timezone):** Em um contexto de **roteiro nômade**, o usuário cruza fusos horários com frequência. O padrão EXIF (`DateTimeOriginal`) frequentemente salva apenas a hora local da câmera sem o *offset* UTC. Além disso, o relógio do dispositivo pode não estar atualizado no momento da foto, gerando registros fora da ordem cronológica real.
* **Falta de Etapa de Revisão/Correção:** O fluxo descrito salva o registro automaticamente sem validação humana. Caso a extração interprete `04/07` como 7 de abril (padrão US) em vez de 4 de julho (padrão BR), o histórico será corrompido silenciosamente sem um fluxo explícito de edição ou reversão (*Undo*).
* **Parâmetros Técnicos de Upload Omissos:** Não há especificação de formatos aceitos (ex: `.jpg`, `.png`, `.webp`, `.heic` do iOS), limite de peso por arquivo, limite máximo de arquivos por lote ou política de redimensionamento/compressão no client antes do envio.

---

## `mapeamento_de_estados`: Estados de UI Necessários

O Front-End precisará gerenciar estados em **três níveis**: Container da Timeline, Lote de Upload (Batch) e Item Individual.

### 1. Empty States (Estados Vazios)
* **Timeline Vazia (First-time User):** Estado inicial quando o roteiro não possui nenhum registro histórico. Deve exibir ilustração, mensagem orientativa clara sobre o que enviar (fotos com data ou comprovantes) e a *Dropzone* em destaque.
* **Dropzone Ociosa vs. Drag-over:**
  * *Idle:* Área de clique ou arraste com indicação de formatos e limites suportados.
  * *Drag Active (Válido):* Realce visual indicando que os arquivos podem ser soltos.
  * *Drag Reject (Inválido):* Realce de erro imediato caso o usuário arraste arquivos não suportados (ex: `.pdf`, `.mp4`).
* **Filtro/Busca sem Resultados:** Caso a visualização histórica possua filtros de data e um upload falhe ou caia fora do período filtrado, evitar tela em branco sem explicação.

### 2. Estados de Loading e Processamento
* **Client-side Pre-processing:** Estado breve de validação/geração de *thumbnail* e leitura de metadados locais antes de iniciar o envio.
* **Uploading (Progresso de Rede):**
  * Barra de progresso individual (`0%` a `100%`) com ação de *Cancelar* (`AbortController`).
  * Indicador global do lote (ex: *"Enviando 3 de 10 imagens..."*).
* **Processing (Fila no Servidor):** Após o upload concluir (`HTTP 202 Accepted`), o arquivo entra em processamento. A UI deve exibir:
  * Um **Card Placeholder / Skeleton** na área de pendências ou topo da fila com status *"Extraindo data e hora..."* (shimmer/spinner), diferenciando claramente "enviando arquivo" de "processando dados".
* **Timeline Revalidating:** Estado discreto de sincronização quando o registro é finalizado e inserido na posição cronológica correta da linha do tempo.

### 3. Estados de Resultado, Erro e Recuperação
* **Sucesso em Lote / Toast de Direcionamento:** Feedback visual quando novos pontos entram na linha do tempo, incluindo botão de atalho para rolar até a data inserida (caso não esteja na janela visível atual).
* **Sucesso Parcial (Partial Failure):** Lote misto (ex: 7 concluídos, 1 em processamento, 2 com falha). A UI não pode bloquear os itens que deram certo por causa dos que falharam.
* **Erro de Validação Local (Pré-upload):** Mensagem específica por arquivo (ex: *"Arquivo muito grande (máx 10MB)"* ou *"Formato .HEIC não suportado"*).
* **Erro de Rede / Timeout de Processamento:** Botão de **Tentar Novamente (Retry)** individual por arquivo falho, sem obrigar o usuário a reselecionar todo o lote.
* **Erro de Extração (Data/Hora não encontrada):** Card de ação pendente permitindo **Fallback Manual** (abrir *date/time picker* para o usuário preencher manualmente os dados daquela imagem e concluir o registro).
* **Aviso de Duplicidade:** Estado de alerta caso a imagem já tenha sido enviada anteriormente ou coincida exatamente com um registro existente.

---

## `cenarios_ocultos`: Edge Cases e Unhappy Paths

1. **Navegação ou Fechamento da Aba no Meio do Fluxo:**
   * *Durante o Upload:* Se o usuário fechar a aba ou trocar de rota na SPA, as requisições HTTP serão abortadas. O FE precisa disparar alerta `beforeunload` / *route guard* enquanto houver uploads em andamento.
   * *Durante o Processamento:* Se o usuário fechar a aba após o upload concluir, o servidor continuará processando. Ao retornar à página, o FE precisa consultar um endpoint de status de *jobs* ativos (`GET /itineraries/:id/pending-uploads`) para restaurar os cards em estado *"Processando"*.
2. **Inserção Fora da Área Visível (Scroll/Paginação):**
   * O usuário está visualizando registros de **Dezembro/2026** e faz upload de uma foto de **Janeiro/2025**. O ponto será criado fora da viewport (ou em outra página da paginação). Sem um aviso com link de âncora (*"Registro adicionado em Jan/2025 • Visualizar"*), o usuário assumirá que o sistema perdeu o arquivo.
3. **Upload de Arquivos `.HEIC` / `.HEIF` (Padrão iOS) e Live Photos:**
   * Browsers como Chrome e Firefox em desktop não renderizam previews de arquivos `.heic` nativamente via `URL.createObjectURL()`. O FE falhará ao exibir miniaturas ou calcular dimensões se não houver conversão/tratamento ou restrição clara.
4. **Imagens sem Data ou com Datas Ambíguas/Absurdas:**
   * Fotos editadas ou vindas do WhatsApp sem EXIF.
   * Datas padrão de câmeras desconfiguradas (`01/01/1970`, `01/01/1980`) ou datas no futuro. O sistema deve sinalizar baixa confiabilidade em vez de plotar um ponto em 1970 no roteiro.
5. **Concorrência de Timestamps Idênticos:**
   * Upload de 10 fotos tiradas no mesmo minuto (ou rajada no mesmo segundo). O contrato da API e a lógica de ordenação do FE precisam de um critério de desempate determinístico (ex: `timestamp + filename` ou `created_at` de inserção) para evitar que os itens fiquem "pulando" de posição a cada re-renderização.
6. **Upload Duplicado (Acidental):**
   * Usuário seleciona a mesma pasta duas vezes. O FE deve calcular um hash rápido (ex: SHA-256 via `crypto.subtle.digest` ou checagem combinada de `nome + tamanho + lastModified`) para alertar ou evitar o reenvio desnecessário de arquivos idênticos na mesma sessão.
7. **Processamento Preso ("Zumbi" em Polling/WebSocket):**
   * Se uma fila/worker no back-end falhar silenciosamente, o card ficará em *"Processando..."* eternamente. O FE deve implementar um limite de tentativas/tempo (timeout de UI) oferecendo opção de cancelamento ou retry, e o Back-End deve garantir transição para estado `FAILED` via *Dead Letter Queue*.
8. **Degradação por Renderização de Thumbnails Pesados:**
   * Selecionar 50 fotos de 15MB cada simultaneamente e gerar `FileReader` / `DataURL` síncrono para todas pode travar a thread principal do navegador (OOM crash em mobile). É obrigatório usar `URL.createObjectURL()` (com `revokeObjectURL` no unmount) ou compressão assíncrona via *Web Workers*.

---

## `regras_conflitantes`: Conflitos de Negócio e Falhas de Segurança

### Conflitos de Regra de Negócio
* **"Processamento automático" vs. "Registro disponível logo após" em Múltiplos Arquivos:**
  * *Conflito:* A regra sugere uma transição quase instantânea e síncrona (*"mostra que está processando e logo após fica disponível"*). Contudo, o upload de múltiplos arquivos de alta resolução somado à extração (especialmente se envolver OCR/IA) é uma operação de latência alta e imprevisível.
  * *Ação para o Dev:* Não prender o usuário em uma requisição HTTP síncrona ou modal bloqueante. Desenhar arquitetura orientada a eventos (WebSockets / SSE ou Polling com backoff exponencial) permitindo que o usuário continue navegando na timeline enquanto os itens chegam em lote.
* **"Inclusão automática" vs. Integridade do Histórico:**
  * *Conflito:* Inserir automaticamente sem confirmação do usuário entra em choque com a precisão exigida por um histórico de roteiro quando há incerteza na extração (ex: fuso horário desconhecido ou captura de tela com várias datas).
  * *Ação para o Dev:* Propor ao PO um estado intermediário de **"Recém-adicionado / Baixa confiança"** (badge editável na timeline) para que o registro apareça automaticamente conforme pedido, mas dê controle rápido de ajuste/exclusão ao usuário.

### Riscos de Segurança e Privacidade
* **Stored XSS e Arbitrary File Upload:**
  * Validar apenas a extensão do arquivo ou `file.type` no Front-End é trivialmente burlável. Se o upload aceitar `.svg` (que contém XML/JavaScript executável) ou arquivos maliciosos renomeados para `.jpg`, há risco de XSS armazenado caso a imagem seja servida no mesmo domínio.
  * *Mitigação:* Whitelist estrita de tipos MIME (excluindo `image/svg+xml`) no FE como UX e validação obrigatória de **Magic Bytes** no Back-End, servindo mídias via CDN isolada com `Content-Disposition: attachment` ou cabeçalhos restritos.
* **Ataque DoS (Image Bombs / Pixel Flood) e Exaustão Financeira:**
  * Permitir múltiplos arquivos sem teto máximo abre brecha para envio de centenas de imagens em loop ou arquivos altamente comprimidos que expandem para dimensões gigantescas em memória (ex: PNG 50.000x50.000 px), travando o navegador ao gerar preview e gerando alto custo de infraestrutura/API de OCR no servidor.
  * *Mitigação:* Impor limite máximo por lote (ex: máx. 20 arquivos), tamanho máximo por arquivo (ex: 10MB), checagem de dimensões máximas (`naturalWidth` / `naturalHeight`) e *Rate Limiting* por usuário no upload.
* **Vazamento de Dados Pessoais via EXIF (LGPD/Privacidade):**
  * Metadados EXIF contêm dados sensíveis: coordenadas GPS exatas (podendo expor endereço residencial ou hospedagem atual do nômade), modelo de dispositivo e números de série. Se a imagem original for exibida posteriormente em um roteiro público ou compartilhado sem remoção desses dados após a extração, ocorre vazamento de PII (*Personally Identifiable Information*).
  * *Mitigação:* Garantir junto ao Back-End que, após extrair dia, hora (e eventual coordenada geral da cidade), todos os metadados EXIF originais sejam removidos (*EXIF stripping*) da imagem armazenada/exibida.
* **IDOR (Insecure Direct Object Reference) no Acompanhamento de Status:**
  * Ao implementar o polling ou canal de WebSocket para acompanhar os uploads em processamento, os IDs dos *jobs* devem ser validados contra o token do usuário autenticado para impedir que terceiros enumerem IDs de processamento e acessem metadados de datas/imagens de outros roteiros.