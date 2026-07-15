# Conferência de Materiais com IA — Wilson Sons

Projeto desenvolvido para o **Desafio 1** do curso de Programação com IA da **Kodie Academy**, em parceria com a **Wilson Sons**.

## 📋 Descrição do Problema

A conferência de materiais em projetos navais é hoje um processo manual: engenheiros precisam ler desenhos técnicos de tubulação (piping), extrair manualmente a lista de materiais (BOM — Bill of Materials) e comparar item a item com o que já foi efetivamente embarcado/entregue, registrado no **Jobbook** do projeto. Esse processo é lento, sujeito a erros humanos e não escala bem para desenhos densos, com dezenas de itens.

O desafio proposto foi restrito à disciplina de **tubulação (piping)** — válvulas, tubos, flanges, diâmetros — dentro de uma amostra de desenhos técnicos reais de um projeto naval da Wilson Sons.

## 💡 Solução Desenvolvida

Foi construído um sistema de automação ponta a ponta que:

1. Recebe um desenho técnico (PDF ou imagem) via uma interface web
2. Utiliza **IA generativa (Google Gemini)** para ler o desenho e extrair automaticamente a lista de materiais
3. Compara cada item extraído com os dados reais do **Jobbook** do projeto (planilha oficial de materiais embarcados/entregues)
4. Classifica cada item como **"Ok"** (quantidade confirmada no Jobbook) ou **"Faltando"** (quantidade insuficiente ou item não encontrado)
5. Registra o resultado em uma planilha de log e envia um e-mail-resumo para o solicitante

### Arquitetura

```
Interface Web (Lovable)
        │
        │  upload do desenho + e-mail do solicitante
        ▼
   Webhook (Make.com)
        │
        ▼
 Google Drive (upload do arquivo + geração de link de acesso)
        │
        ▼
 Google Gemini AI (extração da lista de materiais via IA)
        │
        ▼
   Parse JSON (estruturação dos dados extraídos)
        │
        ▼
    Iterator (processa cada item individualmente)
        │
        ▼
 Google Sheets — Search Rows (busca o item no Jobbook por PartID)
        │
        ▼
      Router (Ok  vs  Faltando)
       │                  │
       ▼                  ▼
  Log + Email         Log + Email
   (Ok)              (Faltando)
```

### Tecnologias utilizadas

| Camada | Ferramenta |
|---|---|
| Interface do usuário | Lovable (React) |
| Orquestração/automação | Make.com |
| Extração de dados do desenho | Google Gemini AI |
| Armazenamento de arquivos | Google Drive |
| Base de dados / comparação | Google Sheets (cópia do Jobbook oficial) |
| Log de execuções | Google Sheets |
| Notificação | Gmail |

## ⚙️ Funcionalidades Principais

- **Upload simples**: interface web permite arrastar ou selecionar o desenho técnico (PDF, JPG ou PNG)
- **E-mail dinâmico**: o solicitante informa o próprio e-mail na interface, que recebe o resultado da análise — sem depender de um endereço fixo cadastrado
- **Extração via IA**: o Gemini foi calibrado com um prompt específico para o vocabulário de tubulação naval (válvulas, flanges, diâmetros nominais, tipos de conexão), extraindo `part` (número da peça), `pos` (posição no desenho), `quantidade`, `unidade` e `descrição` de cada item
- **Comparação com dados reais**: a busca é feita contra uma cópia da planilha oficial do Jobbook do projeto (não uma base fictícia), usando o número da peça (`PartID`) como chave de comparação e a quantidade já embarcada (`QtyShipped`) como critério de disponibilidade
- **Classificação automática**: cada item é roteado para "Ok" (quantidade suficiente confirmada) ou "Faltando" (quantidade insuficiente ou peça não encontrada no Jobbook)
- **Log de auditoria**: todas as execuções ficam registradas em uma planilha, com peça, descrição, status, ação recomendada e previsão de chegada (quando disponível)
- **Notificação por e-mail**: um e-mail-resumo (não um e-mail por item) é enviado ao solicitante para cada categoria, com a lista completa formatada

## 🔧 Decisões Técnicas e Simplificações

- **Mime Type dinâmico**: o tipo do arquivo enviado ao Gemini é detectado automaticamente a partir do upload, permitindo tanto PDF quanto imagens sem necessidade de ajuste manual
- **Itens repetidos por posição**: quando a mesma peça aparece em múltiplas posições do desenho (ex.: trechos de mangueira cortados em pontos diferentes), cada ocorrência é tratada individualmente, preservando a granularidade real do desenho técnico, em vez de agregar tudo em uma única linha
- **Simplificação da classificação**: uma distinção inicial entre fornecedores "Nacional" e "Internacional" foi avaliada e descartada, pois essa informação não existe nos dados reais do Jobbook disponíveis. Optou-se por uma classificação binária (Ok / Faltando), mais honesta com os dados disponíveis
- **Limite de resultados na busca**: como o mesmo `PartID` pode aparecer dezenas de vezes no Jobbook (uma linha por embarque/uso), a busca foi configurada para retornar apenas o primeiro resultado, evitando reprocessamento indevido do mesmo item
- **Notificação assíncrona por e-mail**: o resultado da análise é entregue por e-mail, não exibido em tempo real na interface. Essa foi uma escolha consciente para simplificar a arquitetura na entrega atual

## 🚀 Próximos Passos / Considerações para Produção

- **Resposta síncrona na interface**: consolidar os resultados em um JSON estruturado e devolvê-los diretamente à interface web via resposta de webhook, permitindo exibir o resultado da análise na própria tela, sem depender exclusivamente do e-mail
- **Permissões de compartilhamento no Google Drive**: em uso real com desenhos confidenciais da Wilson Sons, a permissão de acesso ao link do arquivo (hoje configurada como "qualquer pessoa com o link", necessária para a IA acessar o conteúdo) deveria ser revisada para um modelo mais restrito, condicionado ao uso de Google Workspace corporativo
- **Filtragem por disciplina no Jobbook**: caso o Jobbook completo do projeto seja usado (não apenas a amostra de tubulação), poderia ser adicionado um filtro por `FunctionCode`/`FunctionDescription` para otimizar a busca
- **Formatação avançada do e-mail**: evolução do corpo do e-mail para um layout em tabela HTML, tornando a leitura de múltiplos itens ainda mais clara
- **Remetente e entregabilidade do e-mail**: no ambiente de teste, os e-mails são enviados a partir de uma conta Gmail pessoal, o que pode fazer com que as mensagens caiam na caixa de **Spam** do destinatário — vale conferir essa pasta ao testar. Em produção, isso seria resolvido utilizando um domínio corporativo verificado (com SPF/DKIM configurados) ou um serviço de e-mail transacional (ex.: SendGrid, Amazon SES), que também permitiria usar um remetente oficial da Wilson Sons em vez de um e-mail pessoal

## 🔗 Links do Projeto

- **Aplicação (interface web):** [conferencia-materiais-ws.lovable.app](https://conferencia-materiais-ws.lovable.app)

## 👤 Autor

Felipe Souza — Aluno da Kodie Academy e do curso de Tecnólogo em Análise e Desenvolvimento de Sistemas (UNINTER)
[GitHub: @F5eli8pe8](https://github.com/F5eli8pe8)
