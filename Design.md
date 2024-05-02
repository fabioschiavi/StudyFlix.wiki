## Esquemas de Mensagens dos serviços

### Upload de Vídeos Educacionais

<br>

| DESCRIÇÃO | TIPO DE DADO|
| -------------- | ----------- |
| Título | String |
| Descrição | String |
| Tags | String |
| Vídeo | MP4 |

<br>

### Sistema de Gamificação

<br>

| DESCRIÇÃO | TIPO DE DADO|
| -------------- | ----------- |
| Pontuação | Float |

<br>

### Autenticação e Segurança

<br>

| DESCRIÇÃO | TIPO DE DADO|
| -------------- | ----------- |
| E-mail | String |
| Senha | String |

<br>

### Autenticação de Cadastro

<br>

| DESCRIÇÃO | TIPO DE DADO|
| -------------- | ----------- |
| Nome | String |
| E-mail | String |
| Senha | String |

<br>

### Interfaces dos Serviços

<br>

| Serviço            | Entrada                                 | Saída                           |
|--------------------|-----------------------------------------|---------------------------------|
| Serviço de Login   | Tabela: autenticação e segurança       | Sucesso! (String)              |
| Serviço de Cadastro| Tabela: autenticação de cadastro        | Sucesso usuário cadastrado! (String) |
| Serviço de Validação de Vídeo | Tabela: Upload de Vídeos Educacionais | Sucesso vídeo postado! (String) |

<br>

### Políticas e SLA's das Operações dos Serviços

| Serviço                   | Políticas                                                                                      | SLAs                                     |
|---------------------------|-----------------------------------------------------------------------------------------------|------------------------------------------|
| Obter dados do vídeo      | - Acesso restrito a usuários autorizados.<br>- Recuperação eficiente dos dados.<br>          | Tempo médio de resposta: 100 ms.<br>Disponibilidade: 99,9%  |
| Atualizar dados do vídeo | - Restrito a usuários com permissões adequadas.<br>- Registro de todas as atualizações.       | Tempo médio de processamento: 200 ms.<br>Disponibilidade: 99,9% |
| Inserir vídeo             | - Validação de conformidade com padrões de conteúdo.<br>- Armazenamento seguro e escalável.   | Tempo máximo de processamento: 500 ms.<br>Disponibilidade: 99,5% |
| Obter aluno pelo e-mail  | - Autenticação e autorização obrigatórias.<br>- Tratamento confidencial dos dados.            | Tempo médio de resposta: 150 ms.<br>Disponibilidade: 99,9%  |
| Atualizar aluno           | - Restrito ao próprio aluno ou a administradores autorizados.<br>- Registro de todas as atualizações. | Tempo médio de processamento: 200 ms.<br>Disponibilidade: 99,9% |
| Obter professor pelo e-mail | - Autenticação e autorização obrigatórias.<br>- Tratamento confidencial dos dados.           | Tempo médio de resposta: 150 ms.<br>Disponibilidade: 99,9%  |
| Atualizar Vídeo           | - Restrito a usuários autorizados.<br>- Registro de todas as atualizações.                   | Tempo médio de processamento: 200 ms.<br>Disponibilidade: 99,9% |


<br>

### Diagrama UML

<br>

<div style="allign:center;">
<img src="https://github.com/fabioschiavi/StudyFlix/blob/main/ICS/DiagramaTeste2.png?raw=true" alt="uc002"/>
</div>
