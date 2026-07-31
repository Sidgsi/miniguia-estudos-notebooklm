# Miniguia de Estudos: Explorando o NotebookLM 🧠
Este repositório contém o projeto prático "Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM" da DIO. 
## 🎯 Contexto e Objetivos
**Assunto escolhido:** Fundamentos de Engenharia de Prompts para Inteligência Artificial.
**Objetivos de estudo:**
* Compreender os princípios básicos para interagir efetivamente com Modelos de Linguagem de Grande Escala (LLMs).
* Aprender a estruturar prompts claros e objetivos para obter melhores resultados.
* Explorar técnicas avançadas de prompting, como Few-Shot Prompting e Chain-of-Thought.
* Utilizar o NotebookLM como uma ferramenta ativa para consolidar e organizar esse conhecimento.
## 📚 Curadoria de Fontes
Para alimentar o NotebookLM e criar uma base de conhecimento sólida, foram selecionadas as seguintes fontes abertas:
1.  **Guia de Engenharia de Prompts da OpenAI** (Artigo web/PDF): Documentação oficial com as melhores práticas para modelos GPT.
2.  **"Prompt Engineering: A Practical Example"** (Artigo em PDF): Um estudo de caso demonstrando a evolução de um prompt simples para um complexo.
3.  **Curso Crash Course de Inteligência Artificial** (Transcrição/Resumo em texto): Material introdutório sobre o funcionamento de LLMs.
4.  **Artigo "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models"** (PDF): Paper fundamental sobre como fazer a IA "raciocinar" passo a passo.
*(Nota: Na prática, você faria o upload dos arquivos PDF ou colaria o texto dessas fontes no seu NotebookLM).*
## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)
Durante a interação com o NotebookLM, testei diversas abordagens para extrair o melhor conteúdo. Aqui estão algumas das tentativas, erros e acertos:
**Tentativa 1 (Prompt inicial - muito amplo):**
*   *Prompt:* "O que é engenharia de prompts?"
*   *Resposta:* O NotebookLM gerou uma resposta genérica e longa, sem focar nas técnicas práticas.
*   *Problema:* Falta de especificidade e direcionamento.

**Tentativa 2 (Melhorando o contexto):**
*   *Prompt:* "Com base nas fontes anexadas, resuma as 3 principais técnicas de engenharia de prompts, dando um exemplo prático para cada uma."
*   *Resposta:* Muito melhor. Ele identificou Zero-Shot, Few-Shot e Chain-of-Thought, mas os exemplos ficaram um pouco confusos.
*   *Problema:* O NotebookLM misturou conceitos de fontes diferentes de forma inadequada.

**Tentativa 3 (Prompt otimizado - "A Cicatriz"):**
*   *Prompt:* "Atuando como um especialista em IA, analise exclusivamente o documento da OpenAI e o paper sobre Chain-of-Thought. Crie uma tabela comparando 'Few-Shot Prompting' e 'Chain-of-Thought', destacando: 1. Definição, 2. Quando usar, 3. Exemplo de estrutura do prompt."
*   *Resposta:* Perfeita. A tabela foi gerada com precisão, separando os conceitos corretamente e focando nas aplicações práticas.
## 🎓 Miniguia de Estudo (Entrega Final)
### Resumos Estruturados
**O que é Engenharia de Prompts?**
É a prática de projetar e refinar as instruções (prompts) dadas a um modelo de IA para otimizar suas respostas. Não se trata apenas de "fazer perguntas", mas de programar a IA usando linguagem natural, fornecendo contexto, restrições e exemplos claros.
**Técnicas Essenciais:**
1.  **Instruções Claras:** Ser específico, evitar ambiguidades e dizer à IA exatamente o que você quer (formato, tom, tamanho).
2.  **Fornecer Contexto:** Dar à IA as informações de fundo necessárias para que ela entenda o cenário antes de responder.
3.  **Few-Shot Prompting:** Mostrar exemplos de entradas e saídas desejadas dentro do próprio prompt para guiar o comportamento do modelo.
4.  **Chain-of-Thought (CoT):** Pedir para a IA explicar seu raciocínio passo a passo antes de dar a resposta final, o que aumenta a precisão em tarefas complexas.
### Glossário
*   **LLM (Large Language Model):** Modelo de linguagem de grande escala treinado em vastas quantidades de texto para entender e gerar linguagem humana (ex: GPT-4, Gemini, Claude).
*   **Prompt:** A entrada de texto (instrução, pergunta, contexto) fornecida ao modelo de IA.
*   **Alucinação:** Quando a IA gera uma resposta falsa, inventada ou que não faz sentido lógico, mas a apresenta de forma confiante.
*   **Zero-Shot Prompting:** Pedir para a IA realizar uma tarefa sem fornecer nenhum exemplo prévio.
*   **Context Window (Janela de Contexto):** A quantidade máxima de texto que a IA consegue "lembrar" e processar em uma única interação.
### Coleção de Prompts Reutilizáveis
Aqui estão prompts que você pode usar no NotebookLM (ou outras IAs) para revisar este tema no futuro:
