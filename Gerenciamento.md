## Métricas e Alertas para o Serviço "Validar Vídeo (MEC)"

### Métrica 1: Taxa de Sucesso na Validação do Vídeo ✅

- **Métrica:** Percentual de vídeos validados com sucesso em relação ao total de vídeos processados.
- **Tipo de Alerta:** Alerta de Desempenho.
- **Incidência Possível:** Se a taxa de sucesso na validação cair abaixo de uma determinada taxa, por exemplo, 90%, pode indicar problemas no processo de validação do vídeo. Isso poderia ser causado por bugs no código de validação, falhas externas de verificação de qualidade de vídeo, ou problemas de infraestrutura. Uma possível incidência seria a interrupção temporária do serviço de validação devido a falhas no sistema, resultando na impossibilidade de disponibilizar novos vídeos para os alunos, porém ainda havendo vídeos já aprovados para os alunos no feed.

### Métrica 2: Tempo Médio de Processamento de Vídeo ⏳

- **Métrica:** Tempo médio, em minutos, que cada vídeo leva para ser totalmente processado, desde a obtenção até a inserção na plataforma.
- **Tipo de Alerta:** Alerta de Latência.
- **Incidência Possível:** Se o tempo médio de processamento dos vídeos aumentar significativamente além de um limite definido, por exemplo, mais de 30 minutos, pode indicar problemas de desempenho. Isso poderia ser causado por sobrecarga de servidores, ineficiências no código de processamento de vídeo ou problemas de rede. Uma possível incidência seria atrasos na disponibilização de novos vídeos para os alunos, afetando o cronograma de entrega de conteúdo educacional.

### Métrica 3: Taxa de Visualização de Vídeos pelos Alunos📊

- **Métrica:** Percentual de vídeos assistidos pelos alunos em relação ao total de vídeos disponibilizados na plataforma.
- **Tipo de Alerta:** Alerta de Engajamento.
- **Incidência Possível:** Se a taxa de visualização dos vídeos pelos alunos diminuir além de um certo limite, por exemplo, menos de 50% dos vídeos sendo assistidos, pode indicar problemas de interesse ou usabilidade. Isso poderia ser causado por falta de relevância do conteúdo, dificuldades de acesso à plataforma, ou problemas de compatibilidade com dispositivos dos alunos. Uma possível incidência seria uma queda no engajamento dos alunos com o material educacional, afetando a eficácia geral do serviço de vídeos educacionais.

## Possíveis ações corretivas

### Métrica 1: Taxa de Sucesso na Validação do Vídeo ✅

<br>

- Identificar e corrigir erros no código de validação.

<br>

- Aprimorar a infraestrutura para melhor estabilidade e escalabilidade.

<br>

- Inclua mais teste de qualidade de vídeo.

<br>

- Configuração de monitoramento contínuo com alertas do sistema.

<br>

- Planejamento de contingência e response para erros e falhas.

<br>

- Configuração e preparação de mensagem para melhor comunicação com usuários.

<br>

- Treinamento regular da equipe responsável

<br>

- Análise pós-incidente para aprendizado contínuo

<br>

### Métrica 2: Tempo Médio de Processamento de Vídeo ⏳

<br>

- Video Processing Optimization: Revisite e otimize o código usado para processar vídeos para alcançar melhor desempenho.

<br>
 
- Criação do escalonamento de servidores: Avalie a capacidade atual do servidor e expanda-a para poder lidar com um aumento de demanda por serviços. 

<br>

- Vídeo cacher: Deploy um sistema de cache para armazenar vídeos que já foram processados e minimizar o processamento repetitivo.

<br>
 
- Monitoramento e alerta: Implemente sistemas de monitoramento para corrigir rapidamente problemas após a detecção.

<br>
 
- Melhorias na infraestrutura de rede : otimize e atualize a infraestrutura usada para transmissão para melhorar a velocidade e a confiabilidade.

<br>

- Comunicar: Informe os usuários sobre quaisquer problemas e forneça um canal para feedback.