DOCUMENTAÇÃO TÉCNICA — SISTEMA DE GESTÃO
ACADÊMICA

1. Visão Geral do Projeto
O Sistema de Gestão Acadêmica é uma aplicação web full stack desenvolvida para gerenciar
informações acadêmicas de alunos, professores e coordenadores. O projeto utiliza tecnologias
modernas no frontend e backend, com integração a serviços de autenticação (Keycloak) e
mensageria (Kafka).
2. Arquitetura do Sistema
O projeto adota a Arquitetura Hexagonal (Ports and Adapters) no backend, separando
claramente a lógica de negócio, a aplicação e a infraestrutura. O frontend se comunica com o
backend por meio de APIs RESTful, e o backend utiliza persistência reativa com banco de
dados relacional.
3. Tecnologias Utilizadas
Frontend: Angular 20, TypeScript, RxJS, Keycloak.js, HttpClient, Guards, Interceptors,
Playwright.
Backend: Quarkus 3.x, RESTEasy Reactive, OIDC (Keycloak), Hibernate Reactive com
Panache, SmallRye Reactive Messaging (Kafka), Jackson, Maven.
Banco de Dados: PostgreSQL (recomendado) com Panache Entities para simplificação do
acesso reativo a dados.
4. Autenticação e Segurança
A autenticação é realizada via Keycloak utilizando o protocolo OIDC. O frontend utiliza a
biblioteca keycloak-js para obter tokens JWT, enquanto o backend valida e autoriza as
requisições via Quarkus OIDC. O sistema possui papéis definidos: aluno, professor e
coordenador.
5. Comunicação entre Frontend e Backend
O frontend envia requisições HTTP para endpoints REST sob o caminho /api. Em ambiente de
desenvolvimento, um proxy redireciona para http://localhost:8080. Em produção, o frontend
pode ser servido pelo mesmo servidor ou por um gateway reverso. As respostas são em JSON
e seguem o padrão RESTful.
6. Estrutura de Pastas
Frontend: src/app/components, services, interceptors, guards, pages. Configurações em
keycloak.config.ts e proxy.conf.json.
Backend: src/main/java dividido em domain, application, infrastructure e web. Recursos de
configuração em src/main/resources/application.properties.
7. Configuração e Execução
Pré-requisitos: Node.js 20+, Java 17+, Maven 3.8+, Docker, PostgreSQL. O projeto pode ser
executado com os comandos npm run dev:all (inicia Keycloak, backend e frontend) ou de forma
separada com npm start e mvn quarkus:dev.
8. Exemplo de Configuração do application.properties
quarkus.http.port=8080
quarkus.oidc.auth-server-url=http://localhost:8081/realms/gestao-academica
quarkus.oidc.client-id=frontend quarkus.oidc.credentials.secret=secret
quarkus.datasource.db-kind=postgresql quarkus.datasource.username=admin
quarkus.datasource.password=admin
quarkus.datasource.reactive.url=postgresql://localhost:5432/gestao_academica
9. Padrões e Boas Práticas
Arquitetura Hexagonal, Clean Code, Reatividade, Interceptores e Guards no frontend,
integração contínua compatível com pipelines CI/CD.
10. Testes
Frontend: testes E2E com Playwright e unitários com Jasmine/Karma. Backend: testes
integrados com JUnit e suporte a Testcontainers para banco de dados temporário.
11. Perfis de Usuário
Aluno: consulta disciplinas e notas. Professor: gerencia turmas e presenças. Coordenador:
administra usuários, cursos e relatórios.
12. Conclusão
O Sistema de Gestão Acadêmica é uma aplicação moderna e modular desenvolvida com
Angular, Quarkus, Keycloak e PostgreSQL, estruturada conforme princípios de Arquitetura
Hexagonal. O projeto está preparado para evolução em ambientes acadêmicos e corporativos