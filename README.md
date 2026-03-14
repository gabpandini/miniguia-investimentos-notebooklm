# 📓 Projeto: Caderno Temático com NotebookLM

## 📝 Descrição
Este repositório documenta a criação de um material de estudo inteligente utilizando o **NotebookLM** (Google), focado em ajudar iniciantes a aprender sobre o mundo dos investimentos. O objetivo é demonstrar como a IA pode ser uma aliada na curadoria de conhecimento e na aprendizagem ativa.

---

## 🎯 Contexto e Objetivos
**Assunto Escolhido:** Guia de Investimentos para Iniciantes

**Objetivos de Estudo:**
Capacitar pessoas com pouco ou nenhum conhecimento em investimentos (que é o meu caso 😅) a darem os primeiros passos com segurança. Este material foca em:

* **Diferenciação:** Renda Fixa vs. Renda Variável;
* **Fundamentos:** Risco, Retorno e Liquidez;
* **Segurança:** Reserva de Emergência e FGC;
* **Estratégia:** Identificação de perfil e diversificação de ativos.

---

## 📚 Curadoria de Fontes
Um dos pilares deste projeto foi a **diversidade de origens e formatos**, garantindo que a base de conhecimento do NotebookLM fosse alimentada por diferentes perspectivas e suportes. Foram selecionadas fontes de grandes empresas financeiras, documentações oficiais e conteúdos educacionais em vídeo.

### 📄 Fontes em Texto (PDF / Artigos)
1.  **SERASA** - [Onde Investir para Iniciantes: Tudo o que é preciso saber](https://www.serasa.com.br/limpa-nome-online/blog/investimentos-iniciantes-pouco-dinheiro/)
2.  **XP** - [Investimentos para iniciantes: 9 opções para investir](https://conteudos.xpi.com.br/aprenda-a-investir/relatorios/investimento-para-iniciantes/)
3.  **GOVBR** - [Programa bem-estar financeiro: Introdução aos Investimentos](https://www.gov.br/investidor/pt-br/educacional/programa-bem-estar-financeiro/programa-bem-estar-financeiro-arquivos/apostila-06.pdf)

### 🎥 Fontes em Vídeo (Transcrições / YouTube)
* **Primo Pobre**: [AULA COMPLETA para INICIANTES que NÃO SABEM POR ONDE COMEÇAR a INVESTIR](https://www.youtube.com/watch?v=Q6x0xnI0uCg&t=41s)
* **Gêmeos Investem**: [AULA OBRIGATÓRIA PARA INVESTIDORES INICIANTES! GANHE DINHEIRO COM SEGURANÇA](https://www.youtube.com/watch?v=qpTVQ616wok)
* **O Primo Rico**: [COMO MONTAR UMA CARTEIRA DE INVESTIMENTOS PARA INICIANTES (NA PRÁTICA)](https://www.youtube.com/watch?v=eMDgWLWOX84)
* **Bruno Perini**: [COMO EU COMEÇARIA A INVESTIR HOJE? | Como começar a investir do zero?](https://www.youtube.com/watch?v=JdoBe9hXRTE)

### 🔍 Inteligência de Dados: Deep Research
> [!TIP]
> **Destaque:** Além dos arquivos enviados, utilizei o **Deep Research** para cruzar os dados teóricos das fontes com as taxas de mercado atuais (Selic/IPCA), trazendo atualidade ao projeto.

---

## 🧠 Engenharia de Prompts e "Cicatrizes"
Nesta seção, documento o processo de interação com a IA para extrair as melhores informações.

### Perguntas Estratégicas Testadas:
* **Prompt 1:** "Resuma os principais investimentos que existem nos documentos que eu enviei."
    * *Resultado:* A IA entregou uma resposta bem estruturada, explicando em uma frase cada investimento e separando em maior/menor risco.
* **Prompt 2:** "Organize uma carteira para alguém que está começando do zero, com R$10.000 reais iniciais e um novo aporte de R$1.000 todos os meses."
    * *Resultado:* A IA demonstrou maturidade, mostrando onde investir os 10 mil iniciais e como organizar os mil reais mensais em novos investimentos. Destacando pontos importantes que foram citados em todas as fontes, como Reserva de Emergência, por exemplo.

### 🛠️ Troubleshooting (Desafios Encontrados)
* **Dificuldade:** Respostas muito longas ou genéricas.
* **Solução:** Implementação de **Prompt Constraint** (restrição), definindo limites de parágrafos ou exigindo formatos de lista (ex: "Resuma em 5 tópicos").

---

## 📖 Miniguia de Estudo (Entrega Final)

### Resumo Estruturado
#### 📈 Guia de Estudos: Fundamentos e Estratégias de Investimento

Este guia consolida os principais conceitos aprendidos e organizados através do NotebookLM, servindo como uma base sólida para investidores iniciantes e intermediários.

## 1. 🏗️ Fundamentos dos Investimentos
> [!IMPORTANT]
Entender a base é a diferença entre apostar e investir com consciência.

* **Investir vs. Poupar:** Enquanto poupar é apenas o ato de reter capital, **investir** é colocar o dinheiro para trabalhar, protegendo o poder de compra contra a **inflação**.
* **O "Tripé" Financeiro:** Toda decisão de investimento deve equilibrar três pilares:
    1.  **Rentabilidade:** O potencial de ganho.
    2.  **Risco:** A chance de perda ou oscilação.
    3.  **Liquidez:** A facilidade de transformar o ativo em dinheiro vivo.
* **Relação Risco x Retorno:** No mercado, quanto maior o retorno esperado, maior tende a ser o risco. Não existem "fórmulas mágicas".

## 2. 📊 Grandes Categorias: Renda Fixa vs. Renda Variável

| Característica | **Renda Fixa** (Empréstimo) | **Renda Variável** (Sociedade) |
| :--- | :--- | :--- |
| **O que é?** | Você empresta dinheiro (Governo/Bancos). | Você se torna sócio (Empresas/Imóveis). |
| **Previsibilidade** | Alta (Taxas fixas ou atreladas a índices). | Baixa (Retorno imprevisível/Oscilação). |
| **Exemplos** | Tesouro Direto, CDB, LCI/LCA. | Ações, FIIs, ETFs e Criptomoedas. |

## 3. 🚀 O Caminho Prático do Iniciante
Ninguém constrói o telhado antes dos alicerces. Siga este fluxo:

1.  **Organização Financeira:** Quitar dívidas caras (cartão de crédito/cheque especial) é o melhor "investimento" inicial.
2.  **Reserva de Emergência:** Acumular de **6 a 12 meses** de custo de vida em ativos de baixo risco e liquidez diária (ex: Tesouro Selic).
3.  **Evite a Poupança:** Rende menos que a inflação e possui a regra do "aniversário", prejudicando a rentabilidade real.

### 🛡️ Estratégia e Perfil de Risco
Seu perfil determina sua tolerância a perdas momentâneas: **Conservador**, **Moderado** ou **Arrojado**.

### 🧩 A Estratégia ARCA (Diversificação)
Para reduzir riscos, divida o patrimônio em quatro classes:
* **A**ções (Brasil)
* **R**eal Estate (Fundos Imobiliários)
* **C**aixa (Renda Fixa/Reserva)
* **A**tivos Internacionais (Proteção em Dólar)

### ⚙️ Aspectos Operacionais e Segurança
* **Corretoras:** Instituições que ligam você ao mercado. Prefira as com **taxa zero** (Inter, Rico, Ágora).
* **Garantia do FGC:** O Fundo Garantidor de Créditos protege até **R$ 250 mil** por CPF/Instituição em CDBs, LCIs e LCAs.
* **Tributação:** Segue a tabela regressiva de IR (quanto mais tempo investido, menos imposto), com exceção de isentos como **LCI, LCA e dividendos de FIIs**.

### 🔍 Cuidados e Erros Comuns
> **💡 Consistência acima de tudo:** O sucesso depende mais da disciplina de fazer aportes mensais do que de acertar o "momento exato" de compra.

* **Fuja de promessas de lucros rápidos.**
* **Não invista no que você não entende.**
* **Desconfie de pirâmides financeiras.**

---

### 🔍 Glossário de Conceitos
* **Tripé do Investimento:** conjunto das três dimensões fundamentais — risco, rentabilidade (retorno) e liquidez — que devem ser analisadas e equilibradas pelo investidor ao escolher qualquer aplicação financeira.
* **Tipos de Renda:** Classificam os investimentos entre renda fixa, na qual a rentabilidade ou forma de cálculo é previsível e conhecida na aplicação, renda variável, cujos retornos oscilam conforme o mercado sem garantia de ganho, e renda híbrida, que mescla características de ambas as modalidades.
* **Perfil do Investidor:** Classificação que identifica a tolerância ao risco, a situação financeira e os objetivos de uma pessoa, categorizando-a geralmente como conservadora, moderada ou arrojada para orientar a escolha das aplicações mais adequadas às suas necessidades.
* **Reserva de Emergência:** montante financeiro de baixo risco e alta liquidez destinado a cobrir imprevistos ou garantir segurança em crises, sendo considerada o primeiro marco essencial na jornada de qualquer investidor.
* **Conceitos Fundamentais:** Baseiam-se no equilíbrio do tripé entre risco, retorno e liquidez, na distinção entre a previsibilidade da renda fixa e a oscilação da renda variável, e na adequação das escolhas aos objetivos pessoais, ao perfil do investidor e à estratégia de diversificação.

---

### ⚡ Prompts Reutilizáveis para Revisão
Use estes prompts para revisar o conteúdo futuramente neste notebook:
1.  *"Resuma os pontos mais importantes sobre investimentos em 5 tópicos."*
2.  *"Aja como um especialista no assunto e monte uma carteira de investimentos para um principiante, utilizando exemplos baseados nas fontes carregadas."*
3.  *"Explique a relação entre Renda Fixa e Renda Variável com base nos documentos carregados."*
4.  *"Crie guidelist para que eu possa identificar qual é meu perfil de investidor."*

---

## 🔗 Links Úteis
* Acesse o Notebook Criado: [Guia de Investimentos para Iniciantes](https://notebooklm.google.com/notebook/7a73706d-6eaa-47b5-8f45-d9505e8a4503)
* [Documentação do NotebookLM](https://notebooklm.google.com/)

---
✨ *Projeto desenvolvido como parte de um desafio do bootcamp **Riachuelo - Cibersegurança** na **DIO**.*
