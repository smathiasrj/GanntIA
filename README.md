# Documentação Funcional - Gantt Intelligence System (v35.17)

🚀 **Visualize o gráfico online:** <a href="https://smathiasrj.github.io/GanntIA/gantt_comJira.html" target="_blank">Clique aqui</a>

## 1. Visão Geral
O **Gantt Intelligence** é uma ferramenta de agendamento e visualização de projetos baseada em navegador. Ele permite a importação de tarefas via CSV, gerenciamento de capacidade de recursos (Devs/QAs) e visualização em gráfico de Gantt com lógica de agendamento automático baseada em prioridades e restrições.

---

## 2. Gestão de Dados (Importação e Exportação)

### 2.1 Importação de CSV
O sistema aceita arquivos CSV com separadores de vírgula (`,`) ou ponto-e-vírgula (`;`).
**Formato Esperado das Colunas:**
1.  **ID**: Identificador único da tarefa.
2.  **Depende**: ID da tarefa da qual esta depende (opcional).
3.  **Data Inicio**: Data fixa desejada (opcional, formato `dd/mm/aaaa` ou `aaaa-mm-dd`).
4.  **Tasks**: Nome da tarefa. Tags como `[DEV]` ou `[QA]` definem o papel.
5.  **Issue (Pai)**: Identificador da História/Épico agrupador.
6.  **Tipo**: Tipo da tarefa (`TASK`, `SUB-TASK`, `BLOCK`, `CONFIG`).
7.  **Horas Estimadas**: Esforço estimado em horas.

**Funcionalidades de Importação:**
*   **Auto-detecção de Papel**: Identifica se a tarefa é de Desenvolvedor ou QA baseado no nome (tags `[DEV]`, `[QA]`).
*   **Detecção de Bloqueios**: Linhas com tipo `BLOCK` são tratadas como impedimentos visuais.
*   **Regras de Capacidade**: Importa regras de capacidade extra salvas anteriormente.
*   **Configuração Base**: Importa a quantidade padrão de Devs, QAs e Horas/Dia salvas no arquivo (`BASE-DEV`, `BASE-QA`, `BASE-HRS`).

### 2.2 Exportação de CSV
Gera um arquivo CSV contendo todo o estado atual do cronograma.
*   **Persistência de Datas**: As datas calculadas ou definidas manualmente são salvas.
*   **Persistência de Regras**: Regras de capacidade extra e configurações base são anexadas ao final do arquivo para restauração futura.
*   **Nome do Arquivo**: `cronograma_atualizado - YYYYMMDD-HHMM.csv`.

### 2.3 Exportação Jira Visual
*   Gera um HTML contendo uma representação visual simplificada (apenas barras coloridas e IDs) das Histórias, útil para colar em campos de descrição do Jira ou Confluence.

---

## 3. Lógica de Agendamento (Scheduling)

O sistema utiliza um algoritmo heurístico de **Resource-Constrained Project Scheduling (RCPSP)**.

### 3.1 Ordem de Prioridade
O agendamento respeita a seguinte hierarquia de restrições:
1.  **Datas Manuais (Travadas)**: Se o usuário define uma data manualmente (no input ou CSV), essa data é respeitada como uma restrição rígida ("Fixed").
2.  **Dependências**: Uma tarefa só pode começar após o término de sua dependência (se houver).
3.  **Ordem do CSV**: Tarefas listadas primeiro no arquivo CSV têm prioridade de alocação de recursos sobre as tarefas listadas depois.

### 3.2 Nivelamento de Recursos (Automatic Leveling)
*   O sistema verifica dia a dia a disponibilidade de recursos (`DEV` e `QA`).
*   Se a capacidade do dia exceder o limite configurado (ex: 2 Devs), a tarefa menos prioritária é movida para o próximo dia útil disponível.
*   **Capacidade Extra**: O sistema considera regras de capacidade extra (adicionadas via modal) no cálculo.

### 3.3 Regras de Tempo
*   **Dias Úteis**: Ignora sábados e domingos automaticamente.
*   **Feriados**: Possui uma lista interna de feriados (hardcoded) que são pulados.
*   **Sprint**: Permite definir o número da Sprint inicial para cálculo de quinzenas no cabeçalho.

---

## 4. Interface e Controles

### 4.1 Cabeçalho de Controle
*   **Início do Projeto**: Define a data mínima para o início de todas as tarefas.
*   **Sprint #**: Define o número da sprint inicial.
*   **Devs / QAs**: Define a capacidade base (quantidade de profissionais disponíveis).
*   **Hrs/Dia**: Define a carga horária padrão diária.

### 4.2 Painel de Lista (Esquerda)
*   Exibe hierarquia: História (Pai) -> Tarefas (Filhos).
*   Permite edição manual de:
    *   **Data de Início**: Ao alterar, a tarefa torna-se "Fixa".
    *   **Horas**: Altera a duração da barra.
    *   **Reset**: Botão de reset aparece em tarefas com data manual para destravá-las e permitir re-agendamento automático.
*   Permite adicionar "Blocks" (impedimentos) manualmente em cada história.

### 4.3 Gráfico de Gantt (Direita)
*   **Barras de Tarefas**:
    *   Azul: Desenvolvimento (`[DEV]`).
    *   Verde: Qualidade (`[QA]`).
    *   Cinza: Outros.
*   **Barras de História (Laranja)**: Barra sumarizadora que cobre visualmente do início da primeira tarefa até o fim da última tarefa daquela história. Mostra a duração em dias corridos.
*   **Barras de Block (Vermelho)**: Indicam períodos de impedimento.
*   **Indicadores de Capacidade**:
    *   Fundo Vermelho na coluna do dia: **Sobrecarga** (Demanda > Capacidade).
    *   Fundo Verde Claro na coluna do dia: **Ociosidade** (Nenhuma demanda).
*   **Tooltip**: Ao passar o mouse sobre uma célula do grid, exibe o detalhe de alocação (ex: "Dev: 3/2 (Sobrecarga)").

---

## 5. Funcionalidades Avançadas

### 5.1 Capacidade Extra
*   Menu "⚙️ Cap. Extra" permite adicionar recursos temporários para datas específicas.
*   Formato: `ROLE, DATA_INICIO, DATA_FIM, QTD`.
*   Essa capacidade é somada à capacidade base para o cálculo de sobrecarga.

### 5.2 Blocks (Impedimentos)
*   Tarefas do tipo `BLOCK` não somam horas no total da história, mas ocupam espaço visual.
*   Servem para sinalizar interrupções externas ou problemas.

---

## 6. Versionamento
*   Versão atual: **v35.17**
*   Descrição: Capacity Export & Import Fixes.
