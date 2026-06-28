# miniguia-estudos-notebooklm
Projeto prático para bootcamp de IA da DIO sobre organização de estudos com NotebookLM

# Contexto e Objetivos
 O assunto escolhido foi nutrição comportamental. Como nutricionista, sinto uma lacuna a ser preenchida para ajudar meus  clientes a terem mais adesão visto que comportamento e emocional influencia diretamente na dieta do indivíduo. 
 Tenho como objetivos a criação e uso desse notebookLM:
- ajudar o paciente a compreender suas ações(comportamentos) diante da comida
- ajudar meu paciente a reduzir episódios de comer emocional
- aumentar a adesão ao plano alimentar
- melhorar experiência e satisfação do paciente com uma alimentação mais equilibrada e saudável
- aumentar resultados do paciente à partir da adesão ao plano alimentar
- aumentar a satisfação do cliente com o cardápio proposto
- aumentar a fidelização de pacientes ao meu tratamento
- proporciona uma verdadeira mudança de hábitos e manutenção dos resultados alcançados


## Contexto e Objetivos
Como nutricionista, percebo a necessidade de integrar ferramentas comportamentais na prática clínica para preencher a lacuna da adesão ao plano alimentar, visto que os fatores emocionais influenciam diretamente as escolhas do paciente. 

Este repositório serve como um caderno temático no NotebookLM para mapear estratégias científicas com os seguintes objetivos de estudo:
* Compreender os gatilhos psicológicos por trás do comer emocional.
* Estruturar técnicas de entrevista motivacional e comunicação para o consultório.
* Criar ferramentas práticas para ajudar o paciente a identificar seus comportamentos diante da comida.
* entender o que está por trás da verdadeira mudança de hábitos e manutenção dos resultados alcançados

### Impacto Esperado na Prática Clínica (Resultados)
A aplicação desse conhecimento visa melhorar a experiência do paciente, potencializar os resultados clínicos através da mudança sustentável de hábitos e, consequentemente, aumentar a fidelização no tratamento.

## 📚 Curadoria de Fontes
Para alimentar a base de conhecimento do NotebookLM, foram selecionadas fontes que unem a literatura de referência da área com artigos de relevância científica:

1. **Livro de Cabeceira (Arquivo Principal):** Nutrição comportamental (Marle Alvarenga et al., Editora Manole). Utilizado como o pilar conceitual para as condutas práticas.
2. **Livro:** O peso das dietas, de Sophie Deram. Usado como complemento. Focado nos aspectos neurocientíficos do comer emocional e na crítica às restrições.
3.  **Livro de Apoio:** *O Poder do Hábito* (Charles Duhigg, Editora Objetiva). Aplicado para compreender a mecânica dos hábitos e estruturar o suporte contínuo.
4. **Artigo Científico:** *A entrevista motivacional na prática do nutricionista* (Disponível no SciELO / Google Acadêmico). Focado em estratégias de comunicação e aumento de adesão.
5. **Artigo Científico:** *Comer emocional e comportamento alimentar: uma revisão de literatura* (Disponível no Google Acadêmico). Diretrizes para identificação de gatilhos psicológicos.
6. Materiais sobre o tema, armazenados em meu drive no google (apostilas de cursos)

## Engenharia de Prompts e "Cicatrizes"
Nesta seção, foram documentados os testes de comandos estruturados no NotebookLM para extrair condutas práticas e simulações clínicas.

### Prompt 1: Roteiro de Mudança Comportamental e WhatsApp
*   **Prompt enviado:** "Você é um especialista em psicologia clínica aplicada à nutrição. Você atende pacientes que querem emagrecer e não voltar a engordar, pois vivem no ciclo de dietas restritivas atrás de resultados imediatos. Crie uma lista de perguntas ou uma ferramenta prática para ser aplicada tanto em consulta como em conversas pelo WhatsApp, capazes de despertar o paciente, fazer ele 'virar a chave', entendendo que a forma como ele tem buscado um resultado sustentável não funciona."

### Prompt 2: Estudo de Caso Prático (O Comer Noturno por Cansaço)
*   **Prompt a ser enviado:** "Com base nos livros de Nutrição Comportamental e O Poder do Hábito, estruture um estudo de caso detalhado de uma paciente mulher, multitarefa, que relata comer emocional à noite por cansaço da rotina. Demonstre o diálogo passo a passo da consulta usando Entrevista Motivacional e mostre como orientá-la a reestruturar esse hábito pelo WhatsApp usando o conceito de Deixa, Rotina e Recompensa."
  
### Prompt 3: Encontrando a motivação e autocomprometimento do paciente
*   **Prompt enviado:**
*  **Prompt enviado: Você é um especialista em Nutrição Comportamental e Entrevista Motivacional. Com base nos livros da Marle Alvarenga e da Sophie Deram, crie um guia passo a passo de como o nutricionista pode, de forma prática na primeira consulta, aplicar perguntas abertas e reflexões para que o paciente encontre sua própria automotivação e se comprometa com o tratamento. Forneça exemplos reais de frases para usar na consulta.

### Cicatrizes e Aprendizados (Troubleshooting)
Durante os testes no NotebookLM, observou-se que as respostas iniciais da IA podem apresentar conceitos muito teóricos ou genéricos (ex: "seja empático com o paciente"). 

* **Estratégia de Correção:** Para extrair o máximo de valor prático, a abordagem utilizada foi refinar o comando solicitando que a IA **reescrevesse a resposta simulando um diálogo real** (contendo as falas exatas da nutricionista e as reações da paciente). Essa técnica permitiu visualizar a aplicação da Entrevista Motivacional na prática e facilitou a internalização das habilidades de condução para as consultas e atendimentos via WhatsApp.
  
## Miniguia de Estudo
Consolidação dos aprendizados práticos e conceituais desenvolvidos para aplicação clínica.

### Resumos Estruturados

*   **Comer Noturno por Cansaço:** O comer emocional no período noturno, frequentemente observado em mulheres multitarefas, funciona como uma válvula de escape para o esgotamento mental do dia. A abordagem comportamental preconiza que o nutricionista não prescreva restrições severas nesse horário (o que aumentaria a ansiedade), mas sim ajude a paciente a identificar o cansaço como o real gatilho, inserindo pausas de descompressão e melhorando a distribuição calórica e de nutrientes ao longo do dia para reduzir a fome física à noite.
*   **Motivação na Primeira Consulta:** A automotivação e o autocomprometimento não são gerados por imposição de metas pelo profissional, mas sim pelo despertar da motivação intrínseca do paciente. Utilizando perguntas abertas, o nutricionista conduz o indivídue a refletir sobre os custos de continuar no comportamento atual e os benefícios reais da mudança, fazendo com que o paciente verbalize o seu próprio desejo e capacidade de mudar.

### Glossário de Termos-Chave

*   **Loop do Hábito:** Conceito neurocientífico estruturado por Charles Duhigg que explica o funcionamento de qualquer comportamento automatizado no cérebro através de três etapas: 
    1. **Deixa (ou Gatilho):** O estímulo físico, emocional ou ambiental que dispara o comportamento (ex: o cansaço ao chegar em casa).
    2. **Rotina:** A ação executada em resposta ao gatilho (ex: buscar um alimento hiperpalatável).
    3. **Recompensa:** A sensação de prazer ou alívio gerada pelo cérebro (ex: dopamina e relaxamento momentâneo). O manejo clínico foca em manter a deixa e a recompensa, modificando apenas a rotina.
*   **Modelo Transteórico:** Modelo psicológico (de Prochaska e DiClemente) que mapeia a prontidão do paciente para a mudança em estágios: Pré-contemplação (não vê problema), Contemplação (sabe que precisa mudar, mas hesita), Preparação (planeja mudar logo), Ação (está mudando de fato) e Manutenção (sustenta o hábito). Na Nutrição Comportamental, o foco é fazer o paciente transitar de forma realista entre esses estágios, evitando o abandono do tratamento.
*   **Entrevista Motivacional:** Estilo de comunicação colaborativo e centrado no paciente, focado em resolver a ambivalência em relação à mudança de comportamento. Em vez de confrontar ou dar conselhos diretos ("você precisa comer salada"), o nutricionista utiliza a escuta reflexiva e o acolhimento para guiar o paciente a encontrar suas próprias razões para mudar, fortalecendo a autonomia e a adesão ao tratamento a longo prazo.

### Prompts Reutilizáveis
Os comandos documentados na seção de Engenharia de Prompts foram salvos para serem reutilizados em futuras revisões ou para treinar a IA com novos estudos de caso dentro do NotebookLM.

