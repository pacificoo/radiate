# Casos de Uso — Radiate (Sistema de Gerenciamento de Simulações FLUKA/LHCb)
 
Projeto da disciplina de Engenharia de Software (UFRJ). Autores: André e Gabriel.
 
## 1. Diagrama de casos de uso
 
![Diagrama de casos de uso](diagrama_casos_de_uso.png)
 
O diagrama cobre a **versão 1 (MVP)**: histórias Must, Should e Could. As histórias Won't (relatório em PDF, limites regulatórios no gráfico, SSO do CERN, link compartilhável e API pública) ficam fora.
 
## 2. Atores
 
| Ator | Tipo | Descrição |
|---|---|---|
| Usuário | Abstrato | Qualquer pessoa que entra no sistema. Todos os outros atores são especializações dele. |
| Leitor de resultados | Abstrato | Quem lista e visualiza simulações. Especializado por Pesquisador, Coordenador, RP Officer e Físico Colaborador. |
| Pesquisador de Radiação | Principal | Envia, edita, exclui e analisa as próprias simulações. |
| Coordenador do Grupo LHCb | Principal | Vê as simulações do grupo, o painel-resumo e o histórico, e compartilha simulações. |
| Oficial de Proteção Radiológica (RP Officer) | Principal | Consulta dados e histórico e verifica a integridade dos arquivos, somente para leitura. |
| Físico Colaborador | Principal | Vê apenas as simulações compartilhadas com ele. |
| Administrador de TI | Principal | Gerencia usuários, limites de armazenamento e backups. |
 
## 3. Lista de casos de uso
 
| ID | Caso de uso | Ator(es) | Relação | Prioridade | Histórias |
|---|---|---|---|---|---|
| UC01 | Autenticar usuário | Usuário | | Must | US03 |
| UC02 | Recuperar senha | Usuário | «extend» UC01 | Must | US03 |
| UC03 | Alterar idioma da interface | Usuário | | Should | US28 |
| UC04 | **Enviar simulação FLUKA** | Pesquisador | «include» UC05 e UC12 | Must | US01, US02, US15, US25 |
| UC05 | Validar e interpretar arquivo | (incluído por UC04) | | Must | US02, US25 |
| UC06 | Listar e buscar simulações | Leitor de resultados | | Should | US06, US10 |
| UC07 | **Visualizar gráficos** | Leitor de resultados | | Must | US04, US16, US26 |
| UC08 | Comparar simulações | Leitor de resultados | «extend» UC07 | Should | US05, US27 |
| UC09 | Exportar gráfico e dados | Leitor de resultados | «extend» UC07 | Could | US09 |
| UC10 | Editar metadados da simulação | Pesquisador | «include» UC12 | Should | US07 |
| UC11 | Excluir simulação | Pesquisador | «include» UC12 | Should | US08 |
| UC12 | Registrar ação no histórico | (incluído por UC04, UC10 e UC11) | | Should | US17 |
| UC13 | Consultar histórico de ações | Coordenador, RP Officer | | Should | US11, US17 |
| UC14 | Verificar integridade do arquivo | RP Officer | | Must | US15 |
| UC15 | Consultar painel-resumo | Coordenador | | Could | US13 |
| UC16 | Compartilhar simulação | Coordenador | | Could | US26 |
| UC17 | Gerenciar usuários e perfis | Administrador de TI | | Must | RF01 |
| UC18 | Configurar limites de upload e espaço | Administrador de TI | | Should | US22 |
| UC19 | Realizar backup e restauração | Administrador de TI | | Should | US23 |
 
**Histórias que não viram caso de uso:** US20 e US21 (Docker e HTTPS) são requisitos não funcionais. US12 e US18 (perfil de consulta) são regras de permissão aplicadas aos casos de uso acima. US14, US19, US24, US29 e US30 são Won't.
 
**Escolha dos casos para detalhar:** UC04 (Enviar simulação FLUKA) e UC07 (Visualizar gráficos) são os maiores. Cada um envolve várias regras, extensões e exceções, e juntos formam o fluxo principal do sistema.
 
- **UC04: Gabriel**
- **UC07: André**
 
---
 
## 4. UC04 — Enviar simulação FLUKA (Gabriel)
 
| Campo | Descrição |
|---|---|
| **ID / Nome** | UC04 — Enviar simulação FLUKA |
| **Ator principal** | Pesquisador de Radiação |
| **Atores secundários** | Nenhum (o sistema chama UC05 e UC12 internamente) |
| **Objetivo** | Guardar no sistema uma simulação FLUKA com seus metadados, para que possa ser listada e visualizada depois. |
| **Prioridade** | Must have (MVP) |
| **Histórias** | US01, US02, US15, US25 |
| **Requisitos** | RF02, RF03, RF04, RNF01 |
| **Frequência de uso** | Várias vezes por semana por pesquisador |
| **Gatilho** | O pesquisador clica em "Nova simulação". |
 
**Pré-condições**
1. O pesquisador está autenticado (UC01) com perfil que permite enviar.
2. O pesquisador tem o arquivo de saída da simulação.
3. O pesquisador ainda não atingiu o limite de espaço definido pelo administrador (UC18).
 
**Pós-condições de sucesso**
- A simulação aparece na lista do pesquisador (UC06).
- O arquivo original está guardado, sem alteração, com seu código de verificação (hash).
- Os dados interpretados, o autor e a data/hora do envio estão gravados.
- O envio está registrado no histórico (UC12).
 
**Pós-condições de falha**
- Nada é gravado (nem simulação, nem arquivo, nem metadados) e o pesquisador recebe uma mensagem com o motivo.
 
**Fluxo principal**
1. O pesquisador seleciona "Nova simulação".
2. O sistema exibe o formulário: arquivo, nome\*, região do detector\*, descrição (opcional). O tipo de estimador é preenchido depois da leitura do arquivo.
3. O pesquisador escolhe o arquivo, preenche nome e região do detector e confirma o envio.
4. O sistema confere os campos obrigatórios, a extensão e o tamanho do arquivo (limite inicial de 100 MB, valor a validar na análise do formato).
5. O sistema calcula o código de verificação (hash) do arquivo e verifica se esse mesmo arquivo já foi enviado pelo pesquisador.
6. O sistema armazena o arquivo original, sem modificá-lo.
7. O sistema executa **UC05 (Validar e interpretar arquivo)** e recebe os dados interpretados e o tipo de estimador.
8. O sistema grava, numa única operação, a simulação, os dados interpretados e os metadados (nome, região, descrição, estimador, autor, data/hora, hash).
9. O sistema executa **UC12 (Registrar ação no histórico)** com a ação "envio".
10. O sistema exibe a confirmação, com o resumo da simulação e o atalho "Visualizar gráficos" (UC07). O caso de uso termina.
 
**Fluxos alternativos**
 
| ID | Passo | Condição | O que acontece |
|---|---|---|---|
| A1 | 4 | Nome ou região do detector em branco | O sistema marca os campos faltantes, mantém os dados já preenchidos e volta ao passo 3. |
| A2 | 4 | Arquivo acima do limite de tamanho | O sistema recusa o arquivo, informa o limite e volta ao passo 3. |
| A3 | 5 | O mesmo arquivo (mesmo hash) já foi enviado pelo pesquisador | O sistema avisa e pergunta se quer enviar mesmo assim. Se sim, continua no passo 6. Se não, termina sem gravar nada. |
| A4 | 3 a 7 | O pesquisador cancela | O sistema descarta o que foi enviado e volta à lista. Nada é gravado. |
| A5 | 10 | O pesquisador escolhe "Enviar outra simulação" | O sistema volta ao passo 2. |
 
**Fluxos de exceção**
 
| ID | Passo | Condição | O que acontece |
|---|---|---|---|
| E1 | 7 | UC05 informa que o formato não é suportado ou que o arquivo está corrompido | O sistema remove o arquivo armazenado, não cria a simulação, mostra o motivo e os formatos aceitos na versão 1 e permite escolher outro arquivo (volta ao passo 3). |
| E2 | 6 a 8 | Falha de armazenamento ou de banco de dados | O sistema desfaz tudo o que foi feito (a gravação é uma operação só), informa o erro e oferece "Tentar de novo". |
| E3 | 3 a 8 | A conexão cai durante o envio | O sistema não grava nada. Quando o pesquisador voltar, o formulário aparece vazio e a simulação não está na lista. |
| E4 | qualquer | A sessão expirou | O sistema pede nova autenticação (UC01) e, depois de entrar, volta ao passo 2. |
| E5 | 4 | O espaço do pesquisador está esgotado | O sistema recusa o envio, informa o espaço usado e o limite e sugere excluir simulações (UC11) ou falar com o administrador. |
 
**Regras de negócio**
- RN1: nome e região do detector são obrigatórios; descrição é opcional.
- RN2: só são aceitos os formatos suportados na versão 1 (inicialmente saída do estimador USRBIN, a confirmar na análise dos formatos do FLUKA).
- RN3: o arquivo original nunca é modificado nem substituído.
- RN4: autor e data/hora são preenchidos pelo sistema e não podem ser editados.
- RN5: o envio é "tudo ou nada": ou o sistema grava a simulação completa, ou não grava nada.
- RN6: o tamanho máximo do arquivo e o espaço por usuário são os definidos em UC18.
 
**Interface** (protótipo da atividade G): tela "Nova simulação", com área para arrastar o arquivo, campos nome, região (lista) e descrição, barra de progresso e mensagens de erro junto ao campo.
 
**Pontos em aberto:** confirmar com o pesquisador os formatos aceitos na v1 (atividade D) e o limite de tamanho realista dos arquivos.
 
---
 
## 5. UC07 — Visualizar gráficos (André)
 
| Campo | Descrição |
|---|---|
| **ID / Nome** | UC07 — Visualizar gráficos |
| **Ator principal** | Leitor de resultados (Pesquisador, Coordenador, RP Officer ou Físico Colaborador) |
| **Atores secundários** | Nenhum |
| **Objetivo** | Mostrar o resultado de uma simulação em gráficos 2D e 1D, com unidades e escala claras, para que o usuário analise os níveis de radiação no detector. |
| **Prioridade** | Must have (MVP) |
| **Histórias** | US04, US16, US26 |
| **Requisitos** | RF05, RNF01, RNF03 |
| **Frequência de uso** | Diária |
| **Gatilho** | O usuário seleciona uma simulação na lista (UC06) e clica em "Visualizar". |
| **Pontos de extensão** | `comparar` (passo 5, UC08) e `exportar` (passo 7, UC09) |
 
**Pré-condições**
1. O usuário está autenticado (UC01).
2. A simulação existe, já foi interpretada com sucesso (UC04/UC05) e o usuário tem permissão para vê-la (é do usuário, do grupo ou foi compartilhada com ele).
 
**Pós-condições de sucesso**
- O gráfico está exibido com título, eixos com unidades e legenda.
- Nenhum dado foi alterado (a visualização é só de leitura).
 
**Pós-condições de falha**
- Nenhum gráfico é exibido, o usuário recebe a mensagem com o motivo e pode voltar à lista. Nenhum dado é alterado.
 
**Fluxo principal**
1. O usuário seleciona uma simulação na lista e clica em "Visualizar".
2. O sistema confere se o usuário tem permissão para ver a simulação.
3. O sistema carrega os metadados e os dados interpretados da simulação.
4. O sistema exibe o gráfico padrão para o tipo de estimador (mapa 2D para dados espaciais, perfil 1D para dados lineares), em escala linear, com título, eixos com unidade, legenda de cores e os metadados (nome, região, autor, data).
5. O usuário ajusta o gráfico: tipo (2D ou 1D, quando houver os dois), escala (linear ou logarítmica) e intervalo dos eixos. *Ponto de extensão: `comparar`.*
6. O sistema atualiza o gráfico a cada ajuste, mantendo as unidades visíveis.
7. O usuário examina o resultado, por exemplo passando o cursor para ver o valor de um ponto. *Ponto de extensão: `exportar`.*
8. O usuário fecha o gráfico e volta à lista. O caso de uso termina.
 
**Fluxos alternativos**
 
| ID | Passo | Condição | O que acontece |
|---|---|---|---|
| A1 | 5 | O usuário escolhe "Comparar com outra simulação" | Executa **UC08 (Comparar simulações)**. Ao terminar, volta ao passo 6. |
| A2 | 7 | O usuário escolhe "Exportar" | Executa **UC09 (Exportar gráfico e dados)**. Ao terminar, volta ao passo 7. |
| A3 | 5 | Escala logarítmica e há valores zero ou negativos | O sistema avisa que esses valores não são mostrados na escala log e os deixa fora do gráfico, sem alterar os dados. |
| A4 | 5 | O usuário define um intervalo dos eixos sem dados | O sistema mostra uma mensagem "sem dados neste intervalo" e mantém o último intervalo válido. |
| A5 | 4 | O arquivo é grande e o gráfico demora | O sistema mostra um indicador de carregamento e libera a tela assim que o gráfico estiver pronto. Meta: até 5 s para arquivos de até 100 MB. |
| A6 | 8 | O usuário escolhe outra simulação | O sistema volta ao passo 1 com a nova simulação. |
 
**Fluxos de exceção**
 
| ID | Passo | Condição | O que acontece |
|---|---|---|---|
| E1 | 2 | O usuário não tem permissão (por exemplo, simulação não compartilhada com o Físico Colaborador) | O sistema nega o acesso, informa que não há permissão, sem revelar dados da simulação, e volta à lista. |
| E2 | 2 e 3 | A simulação foi excluída ou não existe mais | O sistema informa que a simulação não foi encontrada e volta à lista atualizada. |
| E3 | 3 | Os dados interpretados estão indisponíveis ou a verificação de integridade falhou | O sistema informa o problema, sugere reenviar o arquivo (UC04) ou avisar o administrador e não exibe gráfico. |
| E4 | 4 a 6 | Erro ao gerar o gráfico (falha do servidor) | O sistema informa o erro, oferece "Tentar de novo" e mantém a tela anterior. |
| E5 | qualquer | A sessão expirou | O sistema pede nova autenticação (UC01) e, depois de entrar, volta ao passo 1. |
 
**Regras de negócio**
- RN1: todo gráfico mostra título, eixos com unidade e escala usada (US16). A exportação mantém essas informações.
- RN2: a visualização nunca altera a simulação. Usuários com perfil de consulta só podem ver e comparar.
- RN3: o gráfico é gerado a partir dos dados interpretados e guardados no sistema, não dos arquivos do computador do usuário.
- RN4: o Físico Colaborador só vê simulações compartilhadas com ele (UC16).
- RN5: o gráfico padrão usa escala linear. A mudança de escala vale só para a tela aberta.
 
**Interface** (protótipo da atividade G): tela com lista de simulações à esquerda e gráfico à direita; painel de controles com tipo, escala e intervalo; botões "Comparar" e "Exportar".
 
**Pontos em aberto:** definir com o pesquisador quais tipos de gráfico são essenciais na versão 1 (mapa 2D e perfil 1D) e se a escala logarítmica deve ser o padrão para dose.
 
---
 
## 6. Rastreabilidade
 
- Planejamento: UC04 corresponde às atividades K (upload) e L (parser); UC07 corresponde à atividade N (visualização). Os testes de integração (S) e a validação com o usuário (T) usam os fluxos principais e alternativos destes casos de uso como cenários de teste.
- Histórias do usuário: `historias_do_usuario_radiate.xlsx`.
- Desejos e prioridades: [`desejos-moscow.md`](desejos-moscow.md).
 
