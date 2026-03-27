<h1 align="center">
  Miniguia de Estudos: IA Generativa e Ética de Dados
</h1>

<p align="center">
  <i>Este projeto explora o uso da Inteligência Artificial como ferramenta de aprendizagem ativa, focando em regulamentação, ética e segurança de dados no contexto brasileiro.</i>
</p>

<hr>

<h2>Contexto e Objetivos</h2>
<p>
  O assunto que escolhi para seguir com o Desafio da DIO foi a Introdução à Inteligencia Artificial Generativa e a Ética em seu uso, um tema que se situa na fronteira entre a inovação tecnológica e a privacidade. Através de trabalhos de pesquisa este material busca desmistificar o funcionamento dos modelos de linguagem enquanto analisa possiveis mecanismos de proteção.
</p>
<ul>
  <li>Compreender a Natureza dos Modelos.</li>
  <li>Analisar Riscos e Conformidade.</li>
  <li>Explorar a Ética e Mitigação de Vieses.</li>
</ul>

<hr>

<h2>Curadoria de Fontes</h2>
<p>As fontes abaixo foram selecionadas e carregadas no NotebookLM para servir de base para o conhecimento gerado:</p>

<table>
  <tr>
    <th>Documento</th>
    <th>Origem</th>
    <th>Link</th>
  </tr>
  <tr>
    <td>Radar Tecnológico: IA Generativa</td>
    <td>ANPD</td>
    <td><a href="https://www.gov.br/anpd/pt-br/centrais-de-conteudo/documentos-tecnicos-orientativos/radar_tecnologico_ia_generativa_anpd.pdf">Acessar</a></td>
  </tr>
  <tr>
    <td>Revista TECCOGS (Vieses)</td>
    <td>PUC-SP</td>
    <td><a href="https://revistas.pucsp.br/index.php/teccogs/issue/view/2973/495">Acessar</a></td>
  </tr>
  <tr>
    <td>Manual de IA</td>
    <td>INESQ</td>
    <td><a href="https://brasil.ia.inesq.org.br/wp-content/uploads/2025/03/Manual-de-Inteligencia-Artificial-Site-Download.pdf">Acessar</a></td>
  </tr>
  <tr>
    <td>Diretrizes de IA</td>
    <td>UNICAMP</td>
    <td><a href="https://prpg.unicamp.br/wp-content/uploads/sites/10/2025/01/livro-diretrizes-ia-1.pdf">Acessar</a></td>
  </tr>
  <tr>
    <td><a href="https://notebooklm.google.com/notebook/f5074d66-7c53-458e-b15d-5b22fda08ae3">Link do NotbookLM</a></td>
  </tr>
</table>

<hr>

<h2>Engenharia de Prompts e "Cicatrizes"</h2>

<p>
  A construção deste guia não foi um processo linear. Para extrair informações precisas do <b>NotebookLM</b>, utilizei uma abordagem de <i>Prompt Engineering</i> baseada em camadas: partindo de conceitos amplos até a análise técnica comparativa.
</p>

<h3>Metodologia de Interação</h3>
<p>
  Abaixo, detalho a evolução dos prompts utilizados e o raciocínio por trás de cada variação para evitar alucinações e garantir o <i>grounding</i> (ancoragem) nas fontes.
</p>

<table>
  <thead>
    <tr>
      <th>Fase</th>
      <th>Estratégia de Prompt</th>
      <th>Objetivo Técnico</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Exploração</b></td>
      <td><i>"O que é IA Generativa e o que o Manual da INESQ diz sobre ela?"</i></td>
      <td>Validar se a IA indexou corretamente os conceitos fundamentais da fonte primária.</td>
    </tr>
    <tr>
      <td><b>Especificidade</b></td>
      <td><i>"Com base estritamente no documento 'X', explique modelos probabilísticos vs sistemas de regras. Cite páginas."</i></td>
      <td>Forçar a IA a realizar <b>extração de dados citada</b>, minimizando o uso do conhecimento prévio do modelo (General Knowledge).</td>
    </tr>
    <tr>
      <td><b>Impersonificação</b></td>
      <td><i>"Atue como um Especialista em Proteção de Dados (DPO). Analise o Radar da ANPD e liste 3 riscos críticos..."</i></td>
      <td>Alterar o tom da resposta para um nível executivo e focado em <b>análise de risco/compliance</b>.</td>
    </tr>
    <tr>
      <td><b>Síntese Ética</b></td>
      <td><i>"Considerando os artigos da TECCOGS sobre vieses, crie um checklist de 5 pontos para desenvolvedores..."</i></td>
      <td>Transformar teoria acadêmica em <b>documentação técnica acionável</b>.</td>
    </tr>
  </tbody>
</table>

<h3>Troubleshooting e Cicatrizes</h3>
<p>
  Durante o desenvolvimento, encontrei desafios que moldaram o resultado final:
</p>

<details>
  <summary><b>Incidente de Verificação de Fontes</b></summary>
  <p>
    <b>O Problema:</b> Ao tentar cruzar as recomendações éticas da UNICAMP com o checklist de vieses da PUC-SP, a IA retornou uma nota de verificação crítica.
  </p>
  <p>
    <b>A Cicatriz:</b> O documento fornecido da UNICAMP, apesar de ser uma referência institucional, focava especificamente na tecnologia <i>Maritalk</i> e afiliações, não contendo um guia de diretrizes éticas genéricas como eu supus inicialmente.
  </p>
  <blockquote>
    <i>"Nota de verificação de fontes: as fontes fornecidas não contêm um documento com diretrizes éticas de autoria da UNICAMP... este checklist foi embasado estritamente nos manuais de governança presentes no acervo."</i>
  </blockquote>
  <p>
    <b>Solução e Raciocínio:</b> Em vez de forçar a IA a inventar dados, aceitei a limitação da fonte. Isso demonstra que <b>é mais importante ter uma resposta fundamentada em 'silêncio' (ausência de dado) do que uma alucinação plausível.</b> Reajustei o prompt para focar na fusão entre TECCOGS e os manuais de governança da ANPD/INESQ.
  </p>
</details>

<br>

<details>
  <summary><b>Refinamento de Comparação Probabilística</b></summary>
  <p>
    <b>Dificuldade:</b> Inicialmente, a IA tendia a ser muito genérica sobre "o que é IA".
  </p>
  <p>
    <b>Ajuste:</b> Inseri a restrição <i>"explique como eles diferem de sistemas baseados em regras"</i>. Isso forçou o NotebookLM a buscar o contraste técnico presente no Manual da INESQ, resultando em uma explicação muito mais rica para o glossário final.
  </p>
</details>

<hr>

<h2 >Miniguia de Estudo: Inteligência Artificial e Ética</h2>

<p>
  Este guia consolida os principais pilares explorados durante o projeto, servindo como material de referência para desenvolvedores e profissionais de dados que buscam alinhar inovação tecnológica e conformidade ética.
</p>

<h3>1. Resumos Estruturados</h3>

<details>
  <summary><b>A Natureza da IA Generativa</b></summary>
  <p>
    Diferente dos sistemas tradicionais baseados em regras rígidas ("se X, então Y"), a IA Generativa utiliza <b>modelos probabilísticos</b>. Eles funcionam prevendo a próxima unidade de informação (token) com base em padrões estatísticos extraídos de vastos conjuntos de dados. 
  </p>
  <ul>
    <li><b>Ponto Crítico:</b> Essa natureza probabilística é o que permite a criatividade da IA, mas também é a origem das "alucinações" e da opacidade algorítmica.</li>
  </ul>
</details>

<details>
  <summary><b>Riscos e Conformidade (Visão ANPD & LGPD)</b></summary>
  <p>
    O uso de modelos generativos impõe desafios diretos à <b>LGPD</b>. Segundo o Radar Tecnológico da ANPD, os riscos principais envolvem:
  </p>
  <ul>
    <li><b>Tratamento de Dados Pessoais:</b> O uso de informações sensíveis para treinamento sem o devido consentimento ou base legal.</li>
    <li><b>Direitos dos Titulares:</b> A dificuldade técnica de excluir dados específicos de um modelo já treinado.</li>
    <li><b>Segurança da Informação:</b> Vulnerabilidades que podem permitir o vazamento de dados inseridos nos prompts (Data Leakage).</li>
  </ul>
</details>

<details>
  <summary><b>Mitigação de Vieses e Ética na Prática</b></summary>
  <p>
    Com base nos estudos da <b>TECCOGS (PUC-SP)</b>, o combate ao racismo e preconceito algorítmico deve ocorrer em três frentes:
  </p>
  <ol>
    <li><b>Curadoria de Dados:</b> Diversificação e higienização das bases antes do treinamento.</li>
    <li><b>Explicabilidade:</b> Desenvolvimento de métodos que permitam auditar por que a IA tomou determinada decisão.</li>
    <li><b>Supervisão Humana (Human-in-the-loop):</b> Garantir que decisões críticas não sejam 100% automatizadas, mantendo o julgamento moral humano como filtro final.</li>
  </ol>
</details>

<h3>2. Glossário de Conceitos Chave</h3>

<table>
  <thead>
    <tr>
      <th>Termo</th>
      <th>Definição Simplificada</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Ancoragem</b></td>
      <td>Técnica de fornecer fontes específicas para a IA, limitando sua resposta ao conteúdo desses documentos para evitar erros.</td>
    </tr>
    <tr>
      <td><b>Vieses Algorítmicos</b></td>
      <td>Preconceitos sistemáticos herdados de bases de dados históricas que podem gerar resultados discriminatórios.</td>
    </tr>
    <tr>
      <td><b>LLM (Large Language Model)</b></td>
      <td>Modelos de linguagem de larga escala treinados em volumes massivos de texto (ex: Maritalk, GPT).</td>
    </tr>
    <tr>
      <td><b>Privacidade desde a Concepção</b></td>
      <td>Abordagem que integra a privacidade e a proteção de dados desde a concepção de um sistema ou modelo de IA.</td>
    </tr>
    <tr>
      <td><b>Explicabilidade</b></td>
      <td>A capacidade de entender e descrever como um modelo de IA chegou a um determinado resultado.</td>
    </tr>
  </tbody>
</table>

<h3>3. Biblioteca de Prompts Reutilizáveis</h3>

<p>Use estes prompts para revisar ou expandir o conhecimento sobre este tema no futuro:</p>

<table>
  <thead>
    <tr>
      <th>Finalidade</th>
      <th>Prompt de Comando</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Auditoria Ética</b></td>
      <td><code>"Analise o texto [INSERIR TEXTO] e identifique potenciais vieses ou estereótipos com base nas diretrizes da TECCOGS."</code></td>
    </tr>
    <tr>
      <td><b>Resumo Técnico</b></td>
      <td><code>"Explique o conceito de [CONCEITO] presente no Manual da INESQ de forma simplificada para um desenvolvedor júnior."</code></td>
    </tr>
    <tr>
      <td><b>Cruzamento de Fontes</b></td>
      <td><code>"Compare as visões da ANPD e da UNICAMP sobre a segurança no uso de grandes modelos de linguagem (LLMs)."</code></td>
    </tr>
    <tr>
      <td><b>Simulação de Risco</b></td>
      <td><code>"Atue como um DPO. Avalie se o uso de IA generativa para [CASO DE USO] respeita o princípio de minimização de dados da LGPD."</code></td>
    </tr>
  </tbody>
</table>
<hr>

<p align="center">Desenvolvido por <a href="https://github.com/BrenoMSO">Breno MSO</a></p>
