# linkding — Projeto DevSecOps

**Segurança de Software e Aplicacional**  
Licenciatura em Tecnologias Digitais e Segurança da Informação (LTDSI) — 2026/2027  
Parte II — DevSecOps

## 1. Enquadramento e objetivos

Este repositório contém a solução desenvolvida no âmbito da Parte II do projeto de Segurança de Software e Aplicacional, utilizando como referência a aplicação open source [linkding](https://github.com/sissbruecker/linkding), na versão 1.46.2.

O linkding é uma aplicação web de gestão de bookmarks que permite guardar, organizar e consultar ligações. A aplicação utiliza Python e Django, componentes frontend em JavaScript e uma base de dados, sendo possível executá-la em contentores Docker.

O objetivo desta parte do trabalho consiste em integrar práticas de segurança num pipeline CI/CD automatizado através do Jenkins. Pretende-se detetar problemas de segurança no código-fonte, nas dependências, nas configurações e na imagem da aplicação, bem como analisar o seu comportamento em execução. Os resultados são utilizados para aplicar critérios de aprovação e documentar os riscos identificados.

A solução segue os princípios de *Shift Left Security*, antecipando verificações de segurança para as fases iniciais do desenvolvimento, e de *Continuous Security*, repetindo essas verificações ao longo das alterações ao repositório.

O Change Request CR-01 — Comentários em Bookmarks, analisado na Parte I, é uma alteração hipotética. Não foi implementado nesta versão. A relação entre os mecanismos de segurança do pipeline e os requisitos desta funcionalidade é apresentada na secção 9.

**Repositório do grupo:** https://github.com/ciroLigeiro/linkding

## 2. Estrutura do repositório

Os principais ficheiros introduzidos ou utilizados para a solução DevSecOps são:

```text
linkding/
├── Jenkinsfile
├── README.md
├── .gitignore
├── ci/
│   ├── Dockerfile.bandit
│   ├── Dockerfile.tests
│   └── zap-rules.tsv
├── devsecops/
│   ├── compose.yaml
│   └── jenkins/
│       └── Dockerfile
├── docker/
│   └── default.Dockerfile
├── bookmarks/
├── pyproject.toml
├── uv.lock
├── package.json
└── package-lock.json
```

| Ficheiro ou diretório | Finalidade |
| --- | --- |
| `Jenkinsfile` | Define as etapas do pipeline, os Security Gates e as ações executadas no final. |
| `devsecops/compose.yaml` | Configura a infraestrutura Jenkins e Docker-in-Docker. |
| `devsecops/jenkins/Dockerfile` | Prepara a imagem Jenkins com Git, Python, Docker CLI, Buildx e plugins Pipeline e Git. |
| `ci/Dockerfile.tests` | Prepara o ambiente de testes com Python, Node.js, npm, uv e dependências de compilação. |
| `ci/Dockerfile.bandit` | Prepara o ambiente de execução do Bandit 1.8.6. |
| `ci/zap-rules.tsv` | Define as regras de segurança do OWASP ZAP que devem provocar a falha da execução. |
| `docker/default.Dockerfile` | Dockerfile da aplicação de referência, utilizado para construir a imagem linkding. |
| `uv.lock` e `package-lock.json` | Registam as dependências Python e JavaScript, respetivamente. |
| `.gitignore` | Exclui, entre outros ficheiros, os relatórios gerados e o arquivo temporário da imagem Docker. |

## 3. Pré-requisitos

Para reproduzir o trabalho é necessário:

- Git;
- Docker com suporte para contentores Linux;
- Docker Compose v2 (comando `docker compose`);
- Ligação à Internet para obter o código, as imagens Docker, as dependências e as bases de dados de vulnerabilidades;
- Acesso ao repositório GitHub;
- Espaço em disco e recursos suficientes para construir as imagens e executar as análises.

Em Windows ou macOS pode ser utilizado o Docker Desktop, devidamente iniciado. Em Linux pode ser utilizado o Docker Engine com o plugin Docker Compose.

Não é necessário instalar Jenkins, Python, Node.js, Bandit, Trivy ou ZAP diretamente no computador. Esses componentes são disponibilizados ou executados através de contentores. Recomenda-se executar um pipeline de cada vez nesta infraestrutura.

Verificar os pré-requisitos no terminal:

```bash
git --version
docker version
docker compose version
```

O porto 8080 do computador deve estar disponível para o Jenkins.

## 4. Instalação e configuração do ambiente

### 4.1. Obter o código-fonte

Abrir um terminal e executar:

```bash
git clone https://github.com/ciroLigeiro/linkding.git
cd linkding
git checkout master
```

Caso o repositório já esteja clonado, basta atualizar a cópia local:

```bash
git pull
```

Todos os comandos Docker Compose apresentados neste documento devem ser executados a partir da raiz do repositório.

### 4.2. Iniciar a infraestrutura DevSecOps

```bash
docker compose -f devsecops/compose.yaml up -d --build
```

Este comando cria a imagem Jenkins, inicializa a área de trabalho e inicia os serviços necessários.

```bash
docker compose -f devsecops/compose.yaml ps -a
```

O serviço `workspace-init` pode aparecer como terminado com código 0, uma vez que a sua função é apenas preparar as permissões do volume de trabalho.

O ficheiro Compose configura três serviços:

- **workspace-init:** ajusta as permissões da pasta de trabalho partilhada;
- **docker:** executa um daemon Docker-in-Docker para criar e executar os contentores do pipeline;
- **jenkins:** disponibiliza a plataforma de automatização e comunica com o daemon Docker através de uma ligação TLS interna.

Os volumes mantêm as configurações do Jenkins, os certificados TLS, os dados do daemon Docker e a área de trabalho partilhada entre os serviços. O Jenkins é disponibilizado apenas no endereço local do computador.

A porta **8080** destina-se à interface do Jenkins. A porta **9090** é utilizada pela aplicação linkding dentro da rede Docker criada pelo pipeline e não é publicada no computador.

> **Nota de segurança:** a infraestrutura Docker-in-Docker utiliza um contentor privilegiado. Esta configuração destina-se ao ambiente laboratorial controlado e não deve ser exposta a utilizadores não autorizados ou reutilizada diretamente em produção. Apenas deve ser executado código de repositórios de confiança.

### 4.3. Configuração inicial do Jenkins

1. Abrir [http://localhost:8080](http://localhost:8080).
2. Se for apresentada a página de desbloqueio inicial, obter a palavra-passe temporária com:

   ```bash
   docker compose -f devsecops/compose.yaml exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```

3. Introduzir a palavra-passe apresentada no terminal.
4. Selecionar **Install suggested plugins**, se solicitado.
5. Criar uma conta de administrador local.
6. Manter o URL do Jenkins como `http://localhost:8080/` e concluir a configuração.

A palavra-passe inicial e as credenciais do administrador não devem ser incluídas no repositório, nos relatórios ou em capturas de ecrã.

Se o Jenkins já tiver sido configurado anteriormente, basta iniciar sessão com a conta existente. As configurações são preservadas no volume `jenkins-home`.

### 4.4. Plugins

Em **Manage Jenkins > Plugins**, confirmar a instalação dos seguintes plugins:

| Plugin | Finalidade |
| --- | --- |
| Pipeline | Execução de pipelines definidos no Jenkinsfile. |
| Git | Integração com o repositório GitHub. |
| Pipeline: Stage View | Visualização gráfica das etapas e dos respetivos resultados. |

Os plugins Pipeline e Git são instalados pelo Dockerfile do Jenkins. O Stage View pode ser instalado manualmente, caso não esteja disponível. É recomendado para facilitar a visualização dos resultados, mas não é necessário para executar o pipeline.

Se a instalação solicitar o reinício do Jenkins, aguardar alguns instantes e voltar a abrir a interface.

### 4.5. Criar o pipeline no Jenkins

1. Na página inicial do Jenkins, selecionar **New Item**.
2. Introduzir o nome `linkding-devsecops`.
3. Selecionar o tipo **Pipeline** e carregar em **OK**.
4. Na secção **Pipeline**, preencher os seguintes campos:

   | Campo | Valor |
   | --- | --- |
   | Definition | Pipeline script from SCM |
   | SCM | Git |
   | Repository URL | `https://github.com/ciroLigeiro/linkding.git` |
   | Credentials | None, se o repositório estiver público; caso contrário, configurar uma credencial de leitura autorizada. |
   | Branch Specifier | `*/master` |
   | Script Path | `Jenkinsfile` |

5. Selecionar **Save**.
6. Selecionar **Build Now** para iniciar a primeira execução.

O Jenkins obtém o código e a definição do pipeline diretamente do GitHub. Por este motivo, alterações efetuadas apenas na cópia local do repositório não são utilizadas até serem disponibilizadas na branch configurada.

### 4.6. Atualização e execução automática

O Jenkinsfile contém a configuração:

```groovy
triggers {
    pollSCM('H/2 * * * *')
}
```

Esta configuração permite ao Jenkins verificar periodicamente, aproximadamente a cada dois minutos, se existem alterações no repositório. Depois de o job ter sido executado e o trigger registado, uma alteração detetada pode iniciar uma nova execução. Também é possível iniciar um build manualmente.

Não é necessário configurar um webhook GitHub, pois essa alternativa não está ativa nesta implementação.

Para atualizar a infraestrutura quando forem efetuadas alterações ao Dockerfile do Jenkins:

```bash
docker compose -f devsecops/compose.yaml up -d --build
```

## 5. Funcionamento do pipeline

O pipeline é executado a partir de uma área de trabalho partilhada em `/workspace/linkding`. As ferramentas são executadas em contentores, permitindo separar as respetivas dependências do ambiente do Jenkins.

A sequência de execução é a seguinte:

```mermaid
flowchart TD
    A["Checkout"] --> B["Verify Docker"]
    B --> C["Automated Tests – Pytest"]
    C --> D["SCA – Trivy"]
    D --> E["SAST – Bandit"]
    E --> F["Configuration and Secret Scan – Trivy"]
    F --> G["Build application image"]
    G --> H["Image scan – Trivy"]
    H --> I["Start application"]
    I --> J["DAST – ZAP Baseline"]
    J --> K["Limpeza e arquivo de relatórios"]
```

O diagrama representa a sequência normal; uma falha técnica numa etapa sem tratamento de erro pode impedir as etapas seguintes. As ações finais de limpeza e arquivo são executadas na secção `post { always { ... } }`.

| Etapa | Descrição |
| --- | --- |
| Checkout | Obtém o código a partir do GitHub, limpa os relatórios anteriores e regista o identificador do commit analisado. |
| Verify Docker | Verifica se o Jenkins consegue comunicar com o daemon Docker. |
| Automated Tests - Pytest | Constrói o ambiente de testes, instala as dependências e executa os testes automatizados com dois processos de trabalho. |
| SCA - Trivy | Analisa as dependências presentes no repositório e deteta vulnerabilidades conhecidas. |
| SAST - Bandit | Analisa estaticamente o código Python presente em `bookmarks/`, excluindo as pastas de testes indicadas no Jenkinsfile. |
| Configuration and Secret Scan - Trivy | Procura configurações potencialmente inseguras e possíveis segredos presentes nos ficheiros analisados. |
| Build application image | Constrói a imagem da aplicação através do Docker Buildx, utilizando o alvo `linkding` do Dockerfile de referência. |
| Image scan - Trivy | Exporta temporariamente a imagem para um arquivo TAR e analisa as dependências existentes na imagem resultante. |
| Start application | Cria uma rede Docker e inicia o contentor da aplicação. Verifica repetidamente o endpoint `/health` até a aplicação responder ou ser atingido o limite de tentativas. |
| DAST - ZAP Baseline | Executa o OWASP ZAP sobre a aplicação em funcionamento na rede interna do pipeline e guarda os resultados. |
| Declarative: Post Actions | Recolhe os logs da aplicação, remove os recursos temporários e disponibiliza os relatórios como artefactos do Jenkins. |

A imagem da aplicação, o contentor e a rede recebem nomes associados ao número da execução (`BUILD_NUMBER`). A opção `disableConcurrentBuilds()` evita a execução simultânea de builds do mesmo job na área partilhada.

Não é efetuada uma publicação automática da imagem num registry nem uma instalação num ambiente de produção. O pipeline termina com a avaliação dos resultados e a disponibilização de evidências num ambiente de teste.

## 6. Ferramentas de segurança e fundamentação

| Ferramenta | Tipo de análise | Justificação |
| --- | --- | --- |
| Pytest | Testes automatizados | Permite verificar o comportamento e as regressões na aplicação Python/Django através dos testes existentes no projeto. |
| Bandit 1.8.6 | SAST (Static Application Security Testing) | Adequado à análise estática de código Python utilizado no backend do linkding. |
| Trivy 0.77.0 | SCA (Software Composition Analysis) | Identifica vulnerabilidades conhecidas em dependências Python e JavaScript, incluindo os ficheiros de dependências bloqueadas. |
| Trivy 0.77.0 | Análise de configurações e segredos | Permite identificar configurações inseguras nos ficheiros suportados, como Dockerfiles, e possíveis credenciais expostas. |
| Trivy 0.77.0 | Container Scanning | Complementa a análise das dependências ao verificar os pacotes efetivamente presentes na imagem construída. |
| OWASP ZAP (imagem `stable`) | DAST (Dynamic Application Security Testing) | Permite verificar aspetos de segurança observáveis nas respostas HTTP da aplicação em execução, incluindo cabeçalhos de segurança. |

O Trivy é utilizado em três etapas distintas para concentrar a análise de dependências, configurações, segredos e imagens numa única ferramenta. Não se considerou necessário acrescentar ferramentas com funções equivalentes apenas para aumentar o número de scanners.

O Bandit e o Trivy têm versões explicitamente definidas. As imagens Jenkins LTS, Docker 28 e ZAP stable utilizam tags que podem ser atualizadas ao longo do tempo, pelo que a versão efetivamente obtida e a base de dados das vulnerabilidades podem variar. A reprodução do procedimento é possível, mas não se garante que os resultados sejam idênticos em todas as datas ou plataformas.

## 7. Security Gates

Os Security Gates definem as condições para considerar uma etapa ou execução aceitável. O seu objetivo é sinalizar automaticamente situações que ultrapassam os critérios de segurança definidos.

| Etapa | Critério implementado | Resultado quando o critério não é cumprido |
| --- | --- | --- |
| Pytest | Comando de testes termina com sucesso (código 0). | FAILURE |
| SCA - Trivy | Ausência de findings de vulnerabilidades com severidade HIGH ou CRITICAL na análise configurada. | FAILURE |
| SAST - Bandit | Ausência de findings com severidade HIGH e confiança MEDIUM ou HIGH, através de `-lll -ii`. | FAILURE |
| Configuration and Secret Scan - Trivy | Ausência de findings HIGH ou CRITICAL dos scanners de configuração e segredos. | FAILURE |
| Image scan - Trivy | Ausência de vulnerabilidades CRITICAL na imagem. | FAILURE |
| Start application | O endpoint de saúde responde dentro do limite de tentativas. | FAILURE; não se inicia o DAST se a aplicação não arrancar. |
| DAST - ZAP | Ausência de regras classificadas como FAIL; os restantes avisos são sinalizados. | FAILURE para código 1; UNSTABLE para código 2, se não existir uma falha anterior. |

Os limiares HIGH e CRITICAL permitem dar prioridade a problemas de maior severidade e reduzir o volume de findings tratados como bloqueantes. No Bandit, a exigência de confiança pelo menos MEDIUM contribui para reduzir alertas menos conclusivos. Na imagem final foi escolhido o limiar CRITICAL, concentrando o bloqueio nas vulnerabilidades de maior severidade. Os problemas abaixo dos limiares não são considerados inexistentes; encontram-se fora da política de bloqueio atual e poderão necessitar de análise complementar.

### 7.1. Regras específicas do ZAP

O ficheiro `ci/zap-rules.tsv` contém duas regras com classificação FAIL:

| ID | Regra | Justificação |
| --- | --- | --- |
| 10020 | Missing anti-clickjacking protection | Prevenir a apresentação indevida da aplicação em páginas de terceiros. |
| 10021 | Missing X-Content-Type-Options | Reduzir riscos relacionados com a interpretação incorreta de tipos de conteúdo pelo browser. |

O caráter bloqueante decorre da política escolhida pelo grupo, não exclusivamente da classificação de severidade atribuída pelo ZAP.

O pipeline interpreta os códigos de saída do baseline scan:

- **0:** análise concluída sem falhas ou avisos que alterem o estado segundo a política;
- **1:** pelo menos uma regra FAIL foi acionada;
- **2:** foram produzidos avisos, sem alertas FAIL;
- **3 ou outro código inesperado:** problema de execução da ferramenta.

Também é verificada a existência de relatórios JSON e HTML não vazios antes de aceitar o resultado da análise.

### 7.2. Porque podem existir etapas a vermelho?

As etapas de testes e análise de segurança utilizam `catchError(buildResult: 'FAILURE', stageResult: 'FAILURE')`. Quando um comando termina com um código de erro, a etapa e a execução ficam assinaladas como falhadas, mas as etapas seguintes podem continuar.

Esta opção permite recolher resultados de diferentes ferramentas numa única execução, mesmo quando uma delas encontra problemas de segurança. O resultado geral FAILURE permanece registado e a execução não deve ser considerada aprovada. Não existe uma etapa de publicação ou deployment de produção que permita contornar essa decisão.

Assim, uma etapa a vermelho pode significar:

- que o scanner detetou findings que acionaram um Security Gate;
- que ocorreram falhas nos testes;
- ou que houve um erro técnico que impediu a ferramenta de executar corretamente.

É necessário distinguir estas situações através da consola e do relatório correspondente. Uma falha técnica não demonstra, por si só, a deteção de vulnerabilidades.

## 8. Consulta e interpretação dos resultados

### 8.1. Consultar os relatórios do Jenkins

1. Abrir [http://localhost:8080](http://localhost:8080).
2. Selecionar o job `linkding-devsecops`.
3. Selecionar o número da execução pretendida.
4. Abrir **Console Output** para consultar os detalhes de cada etapa.
5. Na página da execução, selecionar **Build Artifacts** e descarregar os relatórios.

A localização esperada dos artefactos é:

| Artefacto | Conteúdo |
| --- | --- |
| `pytest.xml` | Resultados dos testes em formato JUnit XML. |
| `trivy-sca.json` | Vulnerabilidades identificadas nas dependências do repositório. |
| `bandit.json` | Findings da análise estática do código Python. |
| `trivy-config.json` | Findings relativos a configurações e segredos. |
| `trivy-image.json` | Vulnerabilidades detetadas na imagem Docker. |
| `zap/zap.html` | Relatório HTML do ZAP para consulta no browser. |
| `zap/zap.json` | Resultados estruturados da análise dinâmica. |
| `zap/zap-rules.tsv` | Regras utilizadas na execução do ZAP. |
| `zap/zap.yaml` (quando gerado) | Configuração produzida pelo ZAP durante a análise. |

Os artefactos são guardados no Jenkins através de `archiveArtifacts`, mesmo quando a execução termina com falhas. A opção `allowEmptyArchive: true` permite terminar o arquivo mesmo quando uma falha anterior impediu a geração dos relatórios. Por isso, deve confirmar-se que os ficheiros esperados existem e são válidos.

A pasta local `reports/` e o arquivo `app-image.tar` não são versionados no Git. Para obter os resultados históricos de uma execução, deve utilizar-se o arquivo dessa execução no Jenkins, e não a pasta de trabalho, que é limpa no início de cada novo build.

### 8.2. Resultados de uma execução de referência

A execução n.º 6, realizada em 18/12/2026, sobre o commit `31a859f2222a63982dfd01534ea0f75f0e48e2d1`, permitiu obter resultados das diferentes ferramentas e construir e iniciar a aplicação. O resultado global foi FAILURE devido aos Security Gates.

A tabela resume os relatórios e registos dessa execução, anteriores à correção do formato de saída do Bandit. Os valores representam findings reportados pelas ferramentas, não vulnerabilidades individualmente confirmadas.

| Análise | Resultado observado |
| --- | --- |
| Pytest | 1300 testes passaram, segundo o registo da consola. O XML apresenta uma discrepância entre o contador agregado e os 1300 elementos de testes, sem falhas ou erros registados; o total deve ser confirmado numa nova execução. |
| SCA - Trivy | 45 ocorrências (40 HIGH e 5 CRITICAL), correspondentes a 41 identificadores distintos. |
| SAST - Bandit | 3 findings de severidade HIGH e confiança HIGH. |
| Configuration and Secret Scan - Trivy | 11 findings de configuração HIGH; não foram encontrados segredos no relatório sujeito aos filtros configurados. |
| Image scan - Trivy | 7 ocorrências CRITICAL, distribuídas entre pacotes do sistema operativo (4) e dependências Python (3). |
| DAST - ZAP | A regra 10021 foi sinalizada como FAIL devido à ausência do cabeçalho X-Content-Type-Options em cinco recursos; a regra 10020 não acionou um FAIL. Foram também registados avisos. |

As contagens de SCA e de análise de imagem não devem ser somadas diretamente, pois existem dependências identificadas em ambas as análises.

### 8.3. Interpretação dos findings e possíveis mitigações

| Finding ou conjunto de findings | Interpretação e ação proposta |
| --- | --- |
| Dependências HIGH/CRITICAL identificadas pelo Trivy | Confirmar as versões afetadas, verificar a aplicabilidade à aplicação e avaliar atualizações compatíveis. Distinguir dependências de desenvolvimento, documentação e execução. |
| Bandit B324 — utilização de MD5 em dois pontos do código | Avaliar o contexto de utilização. O código analisado utiliza MD5 para identificar recursos, como CSS e ficheiros de pré-visualização, e não como mecanismo de proteção de palavras-passe. O risco não deve ser equiparado automaticamente ao de uma utilização criptográfica para autenticação ou integridade. |
| Bandit B602 — utilização de subprocess com shell=True | Rever a construção do comando e a origem dos argumentos. A funcionalidade identificada deve ser contextualizada quanto à sua utilização efetiva; o alerta não demonstra, por si só, a existência de uma injeção de comandos explorável. |
| Trivy DS-0002 — Dockerfiles sem USER não-root | A aplicação utiliza www-data no uWSGI, mas o script de inicialização ainda executa operações com privilégios elevados. Trata-se de uma mitigação parcial, não de um falso positivo inequívoco. Nos Dockerfiles auxiliares, pode ser avaliada a adoção de um utilizador sem privilégios elevados. |
| Findings no Dockerfile Alpine | A variante Alpine está presente no código-fonte, mas não é a imagem construída por este pipeline. Os respetivos findings devem ser distinguidos dos que afetam a variante efetivamente utilizada. |
| Cabeçalhos de segurança assinalados pelo ZAP | Verificar as respostas e o contexto de cada recurso. Avaliar a aplicação de cabeçalhos apropriados, incluindo X-Content-Type-Options, e a definição de uma política CSP adequada à aplicação. |

A existência de um alerta não confirma automaticamente uma vulnerabilidade explorável. Findings devem ser validados, classificados e priorizados em função do contexto. Não foram introduzidas exceções globais para tornar o pipeline verde. Se futuramente for necessária uma exceção, deve ser restrita, fundamentada, documentada e revista periodicamente.

A versão atual do Jenkinsfile gera o relatório Bandit diretamente através da opção `-o /reports/bandit.json`, evitando misturar mensagens de progresso com o conteúdo JSON. A análise anterior foi recuperada para interpretação, mas a execução de referência não corresponde à versão mais recente do ficheiro.

## 9. Relação com a Parte I e o Change Request CR-01

A Parte I aborda a arquitetura AS-IS do linkding e a arquitetura TO-BE resultante da alteração hipotética de comentários em bookmarks. Os mecanismos do pipeline complementam o Threat Modelling através de verificações automatizadas de diferentes classes de riscos.

| Categoria STRIDE / risco contextual | Controlos existentes | Limitação |
| --- | --- | --- |
| Spoofing — comprometimento de credenciais | Trivy Secret Scan e testes existentes | Não comprova que todas as formas de autenticação ou gestão de sessões são seguras. |
| Tampering — alterações indevidas a dados ou execução de código | Bandit, Trivy e Pytest | Não confirma a aplicação de autorização a todas as operações de negócio. |
| Repudiation — ausência de evidências ou rastreabilidade | Registo de commits, logs e artefactos do Jenkins | A rastreabilidade do pipeline não substitui registos de auditoria aplicacionais. |
| Information Disclosure — exposição de informação | Trivy, Bandit e ZAP | Não verifica de forma completa a confidencialidade de objetos pertencentes a diferentes utilizadores. |
| Denial of Service — indisponibilidade da aplicação | Verificação de saúde e análise de dependências | Não são realizados testes de carga, limites de utilização ou resistência a DoS. |
| Elevation of Privilege — utilização indevida de privilégios | Bandit, Trivy Configuration Scan e Image Scan | Não garante a correção das regras de autorização ao nível dos objetos da aplicação. |

Esta tabela relaciona categorias de ameaça com os controlos disponíveis; não substitui a avaliação de risco ou o registo de ameaças específicos da Parte I.

### 9.1. Requisitos de segurança dos comentários

O CR-01 pretende permitir a criação de comentários pessoais associados aos bookmarks próprios. Segundo a interpretação de privacidade adotada, os comentários apenas devem ser acessíveis ao respetivo proprietário. O utilizador deve poder editar e eliminar os comentários que criou. A funcionalidade também prevê formatação Markdown, autor, data de criação, ordenação cronológica e persistência durante a existência do bookmark.

Como esta funcionalidade não foi implementada, os controlos apresentados na tabela seguinte constituem propostas para uma eventual integração futura, não resultados de testes já executados.

| Requisito ou risco do CR-01 | Contributo do pipeline atual | Validação adicional necessária |
| --- | --- | --- |
| Apenas utilizadores autenticados podem criar comentários em bookmarks próprios. | Testes automatizados e análise estática podem apoiar a deteção de regressões. | Criar testes de autenticação e autorização com dois utilizadores distintos, incluindo tentativas de criação em bookmarks de terceiros. |
| Apenas o proprietário pode consultar os comentários. | Pytest fornece a infraestrutura para executar testes desta natureza. | Verificar que o utilizador B não consegue consultar comentários do utilizador A, incluindo tentativas de acesso direto por identificador e através de endpoints de listagem. |
| Edição e eliminação restritas ao autor, com validação da propriedade do bookmark. | Bandit e os testes existentes apoiam a análise geral de segurança. | Criar testes de autorização ao nível dos objetos para leitura, edição e eliminação, com pedidos legítimos e não autorizados. |
| Formatação Markdown segura. | Bandit e ZAP podem auxiliar na identificação de padrões inseguros e problemas nas respostas HTTP. | Testar a sanitização do HTML gerado a partir de Markdown, links e conteúdos maliciosos, incluindo cenários de XSS armazenado num ambiente de testes autenticado. |
| Autor, data e associação ao bookmark corretos. | Pytest permite automatizar verificações de integridade. | Testar que o autor é determinado pelo servidor, que os comentários permanecem associados ao bookmark e que os valores não são manipuláveis indevidamente. |
| Persistência, ordenação e eliminação em conformidade com o ciclo de vida do bookmark. | Pytest e a verificação de saúde apoiam a validação funcional. | Criar testes de persistência, ordenação cronológica e remoção dos comentários quando o bookmark é eliminado, conforme o modelo adotado. |

O ZAP foi configurado como baseline scan sem autenticação e, por isso, não valida o acesso aos comentários privados nem as operações de criação, edição e eliminação. A validação dessas regras exige testes funcionais e de segurança específicos, particularmente para controlo de acesso indevido a objetos (IDOR/BOLA) e XSS armazenado.

## 10. Limitações e considerações de segurança

- A análise estática identifica padrões potencialmente inseguros, mas pode apresentar falsos positivos e não cobre toda a lógica de negócio.
- A análise de dependências depende dos dados de vulnerabilidades disponíveis no momento de execução, das versões detetadas e dos filtros definidos.
- As análises SCA e de configuração percorrem a árvore do repositório. Podem incluir ficheiros de documentação, variantes Docker não executadas e relatórios já gerados durante o build. A pasta `reports/` ainda não está explicitamente excluída nas duas etapas Trivy da versão documentada; uma melhoria possível é excluí-la com `--skip-dirs reports`.
- A análise de segredos é feita nos ficheiros abrangidos pela configuração atual, não incluindo uma auditoria dedicada de todo o histórico Git.
- O ZAP executa uma análise baseline, com spider de duração configurada de um minuto e verificações passivas. Não é um teste de intrusão completo, nem inclui autenticação ou todos os fluxos funcionais.
- A análise de imagem limita o bloqueio e o relatório configurado aos resultados CRITICAL.
- O pipeline não demonstra ausência de vulnerabilidades; demonstra a execução de controlos automáticos e a aplicação de uma política de decisão.
- O ambiente utiliza Docker-in-Docker com privilégios elevados; destina-se exclusivamente ao contexto laboratorial.
- Não foram implementadas políticas de publicação de imagens, assinatura de artefactos ou deployment automático em produção, por não integrarem o âmbito desta solução.

Em caso de identificação e validação de uma vulnerabilidade real, deve ser consultado o ficheiro [SECURITY.md](SECURITY.md) e a política de segurança do projeto original. Deve verificar-se previamente se o problema já é conhecido e seguir o mecanismo de reporte responsável indicado pelos maintainers. Não devem ser efetuados testes intrusivos contra instâncias públicas ou sistemas de terceiros.

## 11. Resolução de problemas

| Problema | Ação recomendada |
| --- | --- |
| Não é possível abrir localhost:8080. | Verificar se o Docker está iniciado e se os serviços do Compose estão operacionais; confirmar que a porta 8080 não está ocupada. |
| Jenkins não aceita a palavra-passe inicial. | Confirmar que está a obter a palavra-passe do serviço Jenkins deste projeto. Se já tiver sido configurado, utilizar a conta de administrador criada. |
| O Jenkins não encontra o Jenkinsfile. | Confirmar o URL do repositório, o acesso, a branch `*/master` e o Script Path `Jenkinsfile`. |
| O Stage View não mostra dados. | Confirmar que o plugin está instalado e executar o pipeline; consultar a consola caso o Jenkinsfile não compile. |
| Undefined section "stage". | Confirmar que todas as etapas `stage(...)` se encontram dentro do bloco `stages { ... }` do Jenkinsfile. |
| Erro de build associado a BUILDPLATFORM ou Buildx. | Reconstruir a imagem Jenkins com o Dockerfile do repositório e confirmar a disponibilidade do plugin Docker Buildx. |
| Aplicação ainda não responde na porta 9090. | Consultar os logs da etapa Start application. Durante o arranque podem ocorrer falhas transitórias até o endpoint de saúde responder. |
| Etapa de análise a vermelho. | Consultar Console Output e o artefacto da etapa para distinguir findings bloqueantes de erros técnicos. |
| Um relatório não está disponível. | Verificar se a etapa foi executada, se o ficheiro foi gerado e se a execução chegou às ações de arquivo. |

Comandos úteis:

```bash
docker compose -f devsecops/compose.yaml ps -a
docker compose -f devsecops/compose.yaml logs --tail=100 jenkins
docker compose -f devsecops/compose.yaml logs --tail=100 docker
docker compose -f devsecops/compose.yaml exec jenkins docker version
docker compose -f devsecops/compose.yaml exec jenkins docker buildx version
```

## 12. Paragem da infraestrutura

Após concluir a utilização:

```bash
docker compose -f devsecops/compose.yaml down
```

Este comando termina os serviços e preserva os volumes nomeados, incluindo os dados e configurações do Jenkins. Na próxima utilização, basta voltar a executar o comando de arranque apresentado na secção 4.

Não utilizar `down -v` para uma paragem normal: essa opção remove os volumes e pode eliminar os jobs, os relatórios e o histórico de execução.

## 13. Conclusão

A integração das ferramentas de segurança no Jenkins permite automatizar os testes e as verificações de segurança do linkding, recolher evidências de diferentes tipos de análise e avaliar cada execução de acordo com critérios previamente definidos.

Uma execução marcada como FAILURE pode representar o funcionamento correto dos Security Gates, e não uma falha de implementação. A interpretação dos resultados, a validação dos findings e a análise das limitações são indispensáveis para que as informações obtidas apoiem decisões fundamentadas de segurança.

A solução constitui uma base para a aplicação continuada de práticas DevSecOps e para a futura introdução de verificações de segurança específicas para o CR-01.

## 14. Referências e documentação

- [Projeto original linkding](https://github.com/sissbruecker/linkding)
- [Documentação do linkding](https://linkding.link/)
- [Jenkins — Getting started with Pipeline](https://www.jenkins.io/doc/book/pipeline/getting-started/)
- [Jenkins — Pipeline Syntax](https://www.jenkins.io/doc/book/pipeline/syntax/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker Buildx](https://docs.docker.com/reference/cli/docker/buildx/build/)
- [Pytest](https://docs.pytest.org/)
- [Bandit](https://bandit.readthedocs.io/)
- [Trivy](https://trivy.dev/)
- [OWASP ZAP — Baseline Scan](https://www.zaproxy.org/docs/docker/baseline-scan/)
- [OWASP — Broken Access Control](https://owasp.org/Top10/2021/A01_2021-Broken_Access_Control/)

**Licença e atribuição:** o linkding é um projeto open source desenvolvido pelos respetivos autores e contribuidores. A licença original encontra-se no ficheiro [LICENSE.txt](LICENSE.txt). Este README documenta as adaptações académicas relativas ao pipeline DevSecOps. Para instruções de utilização e desenvolvimento da aplicação original, consultar a documentação oficial do linkding.
