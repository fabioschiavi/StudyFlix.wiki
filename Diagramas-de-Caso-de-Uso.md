<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/DiagramaCasoUso.png?raw=true" alt="uc002"/>
</div>

### UC01 - Cadastrar Conta Professor
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC01 |
| Atores | Professor |
| Sumário | O Professor pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Média |
| Pré-condição | Sistema deve conter página de cadastro específica com campos de identificação. |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar cadastro | 2 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 3 - Ator informa os dados necessários no formulário apresentado e confirma.| 4 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
|  | 5 - Sistema libera funções de serviço para o usuário. |






### UC02 - UPAR VÍDEO
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC02 |
| Atores | Professor|
| Sumário | o professor irá upar vídeo. |
| Complexidade | Média |
| Pré-condição | Sistema deve ter serviços registrados na base. |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | UCO 01 |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar upload| 2 - Sistema apresenta ao ator opção para realizar um upload de vídeo. |
| 3 - Ator informa os dados necessários e carrega o vídeo.| 4 - Sistema analisa validade dos dados|
|  | 5 - Sistema libera o vídeo |

### UC03 - Cadastrar Conta Aluno
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC03 |
| Atores | Aluno|
| Sumário | O Aluno pode, através do sistema, realizar um cadastro para usufruir de suas funções. |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de cadastro com campos de identificação. |
| Pós-condição |  |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não Há |

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em realizar cadastro | 2 - Sistema apresenta ao ator opção para realizar um cadastro. |
| 3 - Ator informa os dados necessários no formulário apresentado e confirma.| 4 - Sistema analisa validade dos dados, criando a conta e mandando confirmação de e-mail para o ator|
| | 5 - Sistema libera funções de contratação para o usuário. |




### UC04 - Resgatar GiftCard
| | Caso de Uso |
| ------------- | ------------- |
| Identificador | UC04 |
| Atores | Aluno |
| Sumário | Aluno poderá resgatar GiftCard |
| Complexidade | Baixa |
| Pré-condição | Sistema deve conter página de resgate de GiftCards. |
| Pós-condição | |
| Ponto de inclusão | Não Há |
| Ponto de extensão | Não há|

| ATOR | SISTEMA |
| -------------- | ----------- |
| 1 - Ator clica em resgatar giftCard | 2 - Sistema apresenta ao Ator o código para realizar o resgate. |
| 3 - Ator salva o código.| |
