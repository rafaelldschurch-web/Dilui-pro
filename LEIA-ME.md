# DiluiPro Android 1.0.0 — projeto de conversão

## Compilar sem computador Android Studio
Crie um repositório privado no GitHub, extraia este ZIP e envie todos os arquivos e pastas (incluindo `.github`). Na aba Actions, habilite os workflows se necessário e execute `Compilar DiluiPro APK`. Após sucesso, baixe o artefato DiluiPro-Android, extraia e abra o APK debug no Android. Autorize a instalação dessa fonte somente se confiar no arquivo. O APK debug é para testes; a chave debug do runner pode mudar entre compilações. Para atualizações permanentes use uma chave release própria, guardada com segurança. O AAB é não assinado e não está pronto para publicação.

## Computador
Abra esta pasta no Android Studio com JDK 17, SDK 36 e Gradle 8.11.1. Sincronize e use Build APK. Alternativamente instale Gradle 8.11.1 e execute `gradle :app:assembleDebug`. Não há wrapper binário neste pacote; gere com `gradle wrapper --gradle-version 8.11.1` se necessário. Para publicação use Generate Signed Bundle / APK e sua chave privada. Verifique os requisitos vigentes da Play Store antes de publicar.

## Uso
Início: diluição rápida. Diluição: direta, reversa, correção, tabela, histórico e comparação. Produtos: cadastro. Serviços: clientes, atendimentos e orçamentos. Gestão: estoque, finanças, relatórios, etiquetas e configurações. Confira a convenção do fabricante antes de calcular. A: P=V/(X+1); B: P=V/X; água=V-P. Não misture produtos. Use backup JSON da versão web para migrar dados pela tela de configurações. Faça backups periódicos; desinstalar apaga o banco local. Impressão usa o diálogo Android, inclusive salvar como PDF se disponível.

## Arquitetura e auditoria
Os dois arquivos originais tinham HTML idêntico. Foi escolhido WebView nativo Java em vez de Capacitor para evitar dependências extras. HTML embarcado, sem servidor, SQLite privado guarda um documento JSON com os registros existentes (não é um esquema relacional por entidade). Ponte nativa para persistência, exportação e impressão; seletor JSON para restauração. A navegação externa é restrita. Não há permissão de internet. Não foi feita auditoria exaustiva de segurança.

## Testes e limites
Node verificou sintaxe JS e nove casos da fórmula direta (quatro resultados e cinco entradas inválidas). O teste é reproduzível com `node tests/dilution.test.cjs`, que testa a fórmula extraída. Não foi possível compilar ou executar Android: SDK e Gradle ausentes e DNS do servidor de download indisponível. Workflow, Java, interface, persistência, impressão, importação e instalação ainda não foram testados em dispositivo. Não há APK/AAB neste pacote. Recursos web existentes foram preservados, não integralmente auditados. OCR, câmera, QR, biometria, notificações, calendário, fotos, assinatura de documentos, múltiplos itens, estoque avançado por lote, gráficos avançados, demais extras premium e publicação continuam pendentes. Não use como versão comercial validada.
