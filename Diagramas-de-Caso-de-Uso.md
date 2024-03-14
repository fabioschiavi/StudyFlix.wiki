<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/DiagramaCasoUso.png?raw=true" alt="uc002"/>
</div>

### UCO 01 - Cadastrar Conta Professor
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 01 |
| Atores | Professor |
| Sumário | O Professor pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Média |
| Pré-condição | Sistema deve conter página de cadastro específica com campos de identificação. |
| Pós-condição | A conta deve ser capaz de configurar serviços, agendas e aceitar propostas de serviço e pagamentos |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar cadastro | 2 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 3 - Ator informa os dados necessários no formulário apresentado e confirma.| 4 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
|  | 5 - Sistema libera funções de serviço para o usuário. |
### UC 03 - Cadastrar Conta Aluno
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 01 |
| Atores | Cliente |
| Sumário | O Aluno pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição | A conta deve ser capaz de realizar propostas de trabalho, chamados e pagamentos. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar cadastro | 2 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 3 - Ator informa os dados necessários no formulário apresentado e confirma.| 4 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
| | 5 - Sistema libera funções de contratação para o usuário. |




### UCO 03 - CONTRATAR SERVIÇO
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UCO 03 |
| Atores | Cliente |
| Sumário | Cliente contrata um serviço por meio da utilização de filtros, efetuando um pagamento final para sua realização. |
| Complexidade | Média |
| Pré-condição | Sistema deve ter serviços registrados na base. |
| Pós-condição | Serviço deve ser agendado com sucesso, aguardando realização. |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 01 |

| ATOR |SISTEMA |
| ------------- | ------------- |
|1 - O ator especifica suas preferências de busca para um serviço como precificação, local e data| 2 - O sistema mostra para o ator os serviços com base nas preferências especificadas.
|3 - O ator seleciona o serviço desejado. | 4 - O Sistema exibe detalhes do serviço como data, local, Jobber e valores. |
|5 - O ator realiza uma proposta de serviço ao Jobber contratado. | 6 - O sistema notifica o contratado sobre a proposta .|
|| 7 - O Sistema notifica o ator sobre o aceite do serviço. |
|8 - O ator realiza o pagamento, confirmando o processo de contratação||


### UC 02 - Upar vídeo
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC02 |
| Atores | Cliente |
| Sumário | O Professor pode, através do sistema, realizar o upload de vídeos. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de upload de vídeos . |
| Pós-condição | |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não há|

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar Upload | 2 - Sistema apresenta ao Ator o formulário para realizar um Upload de vídeo. |
| 3 - Ator preenche o formulário com as informações e dados do vídeo.| 4 - Sistema analisa e realiza a devolutiva do upload.|
