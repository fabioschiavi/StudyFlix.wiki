## Canvas

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/Canvas.png?raw=true" alt="uc002"/>
</div>

## Modelo de processos As Is

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/DiagramaAsIs.png?raw=true" alt="uc002"/>
</div>

## Modelo de processos To Be

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/To_Be_Login2.png?raw=true" alt="uc002"/>
</div>

**Nome da tarefa: Cadastrar**

***

**Dados da entrada: E-mail e senha**

***

**Sequência das atividades: O professor/aluno deverá colocar seus dados(e-mail e senha) para que seja efetuado o cadastro. Se caso não houver uma conta cadastrada poderá realizar o cadastro no aplicativo.**

***

**Dados de saída: Se caso for identificado e-mail ou senha errada será negado o acesso. Se caso for identificado e-mail ou senha correta será concedido o acesso.**

<br>
<br>
<br>

**Nome da tarefa: Logar**

***

**Dados da entrada: E-mail e senha**

***

**Sequência das atividades: O professor/aluno deverá colocar seus dados(e-mail e senha) para que seja efetuado o login. Se caso não houver uma conta cadastrada poderá realizar o cadastro no aplicativo.**

***

**Dados de saída: Se caso for identificado e-mail ou senha errada será negado o acesso. Se caso for identificado e-mail ou senha correta será concedido o acesso.**

<br>
<br>
<br>

**Nome da tarefa: Validar dados de usuários**

***

**Dados da entrada: E-mail e senha**

***

**Sequência das atividades: O sistema irá verificar os dados dos usuários. Se caso os dados estiverem incorretos será exibida uma mensagem de que os dados estão incorretos, mas caso os dados estiverem corretos será exibida uma mensagem de que os dados estão corretos.**

***

**Dados de saída: Caso o e-mail e senha dos usuários estiverem corretos ou incorretos será exibida uma mensagem especifica com cada _status_.**

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/Upar_to_be.png?raw=true" alt="uc002"/>
</div>

**Nome da tarefa: Enviar vídeo**

***

**Dados da entrada: Arquivo de vídeo**

***

**Sequência das atividades: O professor submeterá o vídeo na plataforma, o vídeo caso esteja com alguma incoerência o professor receberá uma mensagem de erro ao enviar o vídeo, mas caso o envio esteja correto o professor receberá uma mensagem de vídeo postado.**

***

**Dados de saída: Se caso o vídeo for recusado, será enviado uma mensagem de não aceitação e o motivo. Se caso o vídeo for aceito, será enviado uma mensagem de aceitação.**

<br>
<br>
<br>

**Nome da tarefa: Validar dados do vídeo**

***

**Dados da entrada: Dados do vídeo**

***

**Sequência das atividades: O sistema irá validar os dados inseridos pelo professor, o vídeo poderá ser recusado ou aceito**

***

**Dados de saída: Envio das mensagens de não aceitação ou envio do vídeo.**

<br>
<br>
<br>

**Nome da tarefa: Publicar vídeo**

***

**Dados da entrada: Arquivo do vídeo**

***

**Sequência das atividades: Após as devidas verificações o sistema irá publicar o vídeo.**

***

**Dados de saída: Envio da mensagem de sucesso ao publicar.**

<br>
<br>
<br>

**Nome da tarefa: Assistir vídeo publicado**

***

**Dados da entrada: Vídeo publicado**

***

**Sequência das atividades: O aluno poderá assistir o vídeo que fora disponibilizado.**

***

**Dados de saída: Aumento de visualização do vídeo.**

<br>

### Diagrama de Casos de Uso

<br>

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/DiagramaCasoUso.png?raw=true" alt="uc002"/>
</div>

<br>

### Especificações de casos de uso

<br>

**UC01 - Cadastrar Conta Professor**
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


<br>



**UC02 - UPAR VÍDEO**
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

<br>

**UC03 - Cadastrar Conta Aluno**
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

<br>


**UC04 - Resgatar GiftCard**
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


